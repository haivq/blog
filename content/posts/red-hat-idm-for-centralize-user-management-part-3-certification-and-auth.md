---
title: "Red Hat Identity Management (IdM/FreeIPA) trong Homelab - Phần 3: Cấu hình ACME, LDAP và Kerberos cho các dịch vụ khác"
author: "Aperture"
date: 2026-12-18T15:00:00+07:00
categories:
  - LDAP
  - Certificate
  - IdM
  - Red Hat
  - RHEL
  - FreeIPA
  - Day 2
  - Experience
  - Operation
  - Kerberos
tags:
  - ldap
  - certificate
  - ca
  - cert-manager
  - acme
  - idm
  - ipa
  - free-ipa
  - 389-ds
  - redhat
  - rhel
  - operation
  - day-2
  - samba
  - kerberos
  - auth
# cover: "/posts/red-hat-idm-for-centralize-user-management-part-2-day-2/cover.png"
# images:
#   - "/posts/red-hat-idm-for-centralize-user-management-part-2-day-2/cover.png"
---

# Tiếp tục chủ đề còn dang dở

Okay vậy là chúng ta đã cài đăt xong IdM ở [phần 1](/posts/red-hat-idm-for-centralize-user-management-part-1-installation) và đăng kí kèm theo cài đặt phân quyền người dùng ở [phần 2](/posts/red-hat-idm-for-centralize-user-management-part-2-enroll-and-hbac), giờ để tận dụng tối đa các tính năng của IdM, hãy đi tới chủ đề tích hợp IdM vào các ứng dụng ngoại vi. Hai ứng dụng mà tôi thấy hay gặp và hay ho nhất của mà IdM cung cấp chính là:
  - **Tập trung cấp phát certificate tại một nơi, miễn phí, đơn giản:** Không còn tình trạng phải tự self-signed CA và self-signed certificate cho mỗi ứng dụng nữa, tất cả những gì bạn cần làm là chuẩn bị một file [CSR](https://www.globalsign.com/en/blog/what-is-a-certificate-signing-request-csr) để request certificate từ IdM và cả hệ thống chỉ cần trust CA của IdM mà thôi. Tiện lợi hơn nữa, tận dụng tính năng ACME đã có của IdM, thậm chí chúng ta không cần phải can thiệp vào quá trình sinh certificate nữa luôn mà có thể tự động hoá công việc này thông qua [`certbot`](https://certbot.eff.org/) hoặc [`cert-manager`](https://cert-manager.io/)
  - **Tận dụng danh sách user đã có để 1 tài khoản có thể đăng nhập vào tất cả các dịch vụ:** Thông qua LDAP và Kerberos, không còn tình trạng 10 user cho 10 ứng dụng nữa. Nếu bạn cài đặt SSO như [Keycloak](https://www.keycloak.org/) thì có thể tận dụng user database của IdM để làm SSO cho nhiều ứng dụng hơn nữa, chứ không chỉ các ứng dụng hỗ trợ LDAP hay Kerberos

> Note: Tiếp theo bài viết trước, tôi sẽ lấy giả định các domain, realm và server đã tạo là:
>
> - Server hostname: `idm.haivq.local`
> - Domain: `haivq.local`
> - Realm: `HAIVQ.LOCAL`

# Chủ đề 3: Quản lý certificate trên IdM

Như đã đề cập từ phần trước, IdM có thể được sử dụng làm PKI cho toàn bộ hạ tầng. Chúng ta có thể issue ra certificate dựa vào CLI/UI của IdM, hoặc dựa vào tính năng ACME để tự động issue và renew certificate.

Trong bài viết này, tôi sẽ tập trung vào `cert-manager`. Bạn có thể tìm đọc tài liệu tạo certificate thủ công tại:
  - Sử dụng Web UI để sinh certificate: [Request new certificates for a user, host, or service using IdM Web UI](https://docs.redhat.com/en/documentation/identity_management_in_red_hat_enterprise_linux/10/administer-managing_certificates_for_users_hosts_and_services_by_using_the_integrated_idm_ca#requesting-new-certificates-for-a-user-host-or-service-using-idm-web-ui)
  - Sử dụng CLI để sinh certificate: [Request new certificates for a user, host, or service from IdM CA using certutil](https://docs.redhat.com/en/documentation/identity_management_in_red_hat_enterprise_linux/10/administer-managing_certificates_for_users_hosts_and_services_by_using_the_integrated_idm_ca#requesting-new-certificates-for-a-user-host-or-service-from-idm-ca-using-certutil)

## Issue certificate dựa vào `cert-manager` và ACME

Nếu bạn có nhiều workload cần sử dụng tới certificate, không gì tuyệt vời hơn việc có thể tự động hoá việc generate certificate. Ta có thể sử dụng [`certbot`](https://certbot.eff.org) cho Linux và `cert-manager` cho OpenShift/Kubernetes để tự động renew certificate thông qua ACME của IdM. Bài viết này sẽ cover cho `cert-manager` cung cấp certificate cho OpenShift/Kubernetes.

### Bước 1: Cài đặt `cert-manager`

Tôi sẽ không đi quá sâu vào việc cài đặt `cert-manager`. Tham khảo tài liệu sau để cài đặt:

- [Cài đặt sử dụng `kubectl`](https://cert-manager.io/docs/installation/kubectl/) hoặc [sử dụng Helm](https://cert-manager.io/docs/installation/helm/) dùng cho k8s nói chung (bao gồm cả OpenShift).
- Riêng với OpenShift, khuyến nghị cài đặt `cert-manager` operator thay vì cài `cert-manager` bản community: 
    - [Cài đặt operator](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/secure-cert_manager_operator_install_con)

### Bước 2: Trust CA của IdM

Nếu không trust CA của IdM thì mặc định tất cả các `cert-manager` sẽ không thể gọi vào IdM được với lỗi `x509`. Bắt buộc phải cấu hình cho để `cert-manager` trust CA của IdM. Sẽ có vài cách để cấu hình trust CA như sau:

- Cấu hình trực tiếp trong `ClusterIssuer`/`Issuer`, mỗi lần tạo `ClusterIssuer`/`Issuer` mới là sẽ phải cấu hình lại. Phương pháp này rất tiện nếu bạn chỉ tạo một cái `ClusterIssuer` chung cho toàn bộ cluster.
- Với OpenShift, nếu bạn cài đặt `cert-manager` operator, có thể inject CA bằng cách tạo ConfigMap và truyền vào trong `CertManager` CR:
    - Nếu bạn đã trust CA của IdM cho toàn bộ cluster trong proxy CA bundle, thì dùng [hướng dẫn này để tận dụng CA bundle đó](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/secure-cert_manager_proxy_support)

Trong bài viết này, tôi sẽ đề cập đến việc cài đặt CA cho `ClusterIssuer`.

### Bước 3: Tạo `ClusterIssuer`/`Issuer` kết nối tới ACME server của IdM

Nếu bạn không dùng OpenShift hoặc không đi theo hướng inject CA vào `CertManager` CR, thì bước này sẽ hướng dẫn bạn tạo `ClusterIssuer` chứa CA để `cert-manager` có thể gọi vào IdM.

Để lấy được CA, `ssh` vào máy IdM, lấy nội dung certificate tại `/etc/ipa/ca.crt` và paste vào `ClusterIssuer` cần tạo bằng command sau:

```bash
base64 -w 0 /etc/ipa/ca.crt
```

Để tiết kiệm thời gian, ta có thể `curl` trực tiếp vào máy IdM để lấy `ca.crt` như sau:

```bash
curl --insecure https://idm.haivq.local/ipa/config/ca.crt | base64
```

Giờ ta có thể [tạo `ClusterIssuer`](https://cert-manager.io/docs/configuration/acme/http01/) với nội dung như sau:

```yaml
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: ipa-acme
spec:
  acme:
    server: https://ipa-ca.haivq.local/acme/directory
    caBundle: "<nội dung file CA đã base64 ở trên>"
    privateKeySecretRef:
      name: ipa-acme-account-key
    solvers:
      - http01:
            ingress:
                ingressClassName: traefik # lưu ý, tôi sử dụng traefik làm ingress. Nếu bạn sử dụng ingress provider khác, thay thế ingress class vào đây
```

Sau khi apply `ClusterIssuer` ở trên, ta có thể kiểm tra trạng thái bằng lệnh sau:

```bash
kubectl describe clusterissuer ipa-acme
```

Nếu trạng thái của `ClusterIssuer` trông như sau, tức là việc đăng kí lên ACME đã thành công và bạn có thể bắt đầu issue certificate từ `ClusterIssuer` này:

```
Status:
  Acme:
    Last Private Key Hash:  6WlsbrZYV+GIens6DG0e7sirn5Z5U/nAemiSfsYmJe0=
    Uri:                    https://idm.haivq.local/acme/acct/IGL-libZUXbrSakjM5k0k4ZhInDxGQqUohUDhhczmsk
  Conditions:
    Last Transition Time:  2026-11-18T16:42:13Z
    Message:               The ACME account was registered with the ACME server
    Observed Generation:   1
    Reason:                ACMEAccountRegistered
    Status:                True
    Type:                  Ready
```

Giờ muốn ingress tự động lấy certificate từ IdM, bạn có thể theo [hướng dẫn này](https://cert-manager.io/docs/usage/ingress/) để `cert-manager` thực hiện công việc của mình.

# Chủ đề 4: Tích hợp LDAP để làm user provider cho các dịch vụ khác

Vì lõi bên trong của IdM là một Directory Server, bất kì ứng dụng nào có thể kết nối tới IdM thông qua LDAP có thể lấy được danh sách user chứa trong đó. Nhờ vậy thay vì mỗi một ứng dụng ta phải tạo user/password riêng rồi mỗi nơi đổi password một lần, thì chỉ cần tạo user ở trên IdM là tất cả các ứng dụng khác đều tận dụng được thông tin này. Tính năng này rất tiện lợi trong việc quản lý user tập trung và giúp bạn tiết kiệm thời gian và công sức quản lý người dùng ở nhiều ứng dụng khác nhau.

Như ở [phần 1](/posts/red-hat-idm-for-centralize-user-management-part-1-installation), anonymous user không thể truy cập vào Directory Server của IdM để lấy danh sách user được nữa. Bạn bắt buộc phải cấp một system account cho dịch vụ khác để truy cập danh sách user.

Giả sử tôi muốn dùng danh sách user trên IdM để làm user trên máy NAS Synology, tôi sẽ sử dụng các command sau để tạo system account:

```bash
ipa sysaccount-add synology-nas-ldap-bind \
  --desc="DSM LDAP bind for IdM user and group lookups" \
  --random # tự sinh password
```

Sau khi tạo xong system account, tôi sẽ lấy thông tin của account này để dùng cho việc LDAP binding trên NAS:

```bash
ipa sysaccount-show synology-nas-ldap-bind --all
```

Kết quả sẽ như sau:
```
dn: uid=synology-nas-ldap-bind,cn=sysaccounts,cn=etc,dc=haivq,dc=local
System account ID: synology-nas-ldap-bind
Description: DSM LDAP bind for IdM user and group lookups
Account disabled: False
Password: True
objectclass: account, simplesecurityobject, top, nsMemberOf
privileged: False
```

Giờ bạn có thể sử dụng thông tin này để kết nối ứng dụng vào IdM. Với trường hợp Synology, bạn đọc hướng dẫn sau để [NAS join LDAP](https://kb.synology.com/en-global/DSM/help/DSM/AdminCenter/file_directory_service_join?version=7) và [cấu hình LDAP sau khi join](https://kb.synology.com/en-global/DSM/help/DSM/AdminCenter/file_directory_service_configuration?version=7)

> Lưu ý: System account ngay sau khi tạo có quyền hạn rất giới hạn, chỉ phục vụ việc lấy thông tin của user/group thông qua LDAP, thậm chí còn không thể login bằng `kinit`. Người dùng phải chủ động thay đổi mật khẩu thông qua giao diện đổi mật khẩu của IdM.
>
> Link đổi mật khẩu của IdM (theo ví dụ đã quy ước) là: `https://idm.haivq.local/ipa/ui/reset_password.html`

# Chủ đề 5: Tích hợp Kerberos để làm authentication server cho các dịch vụ khác

Sẽ có nhiều trường hợp ứng dụng sẽ chỉ sử dụng LDAP để lấy danh sách user, còn khi auth sẽ vòng qua Kerberos (mặc định RHEL khi đăng kí vào IdM cũng sẽ sử dụng Kerberos để auth). Ta có thể tận dụng tính năng Kerberos này cho các ứng dụng cần nó. Một số ví dụ tiêu biểu chính là Kerberos cho server Samba trên Synology.

Để sinh cấu hình dịch vụ và sinh Kerberos keytab, có thể truy cập [link sau để cấu hình trên Web UI](https://docs.redhat.com/en/documentation/identity_management_in_red_hat_enterprise_linux/10/administer-configuring_kerberos_authentication_indicator_policies#associating-authentication-indicators-with-an-idm-service-using-idm-web-ui), hoặc bạn có thể sử dụng CLI theo ví dụ như sau (ví dụ tôi muốn cấu hình Kerberos cho Samba server):

```bash
# Đăng kí NAS vào danh sách host
ipa host-add nas.haivq.local

# Đăng kí dịch vụ mới lên IdM
ipa service-add cifs/nas.haivq.local

# Sinh keytab để ứng dụng sử dụng
ipa-getkeytab -k /tmp/cifs_nas_synology.keytab -p cifs/nas.haivq.local
```

Lúc này hãy cầm keytab lưu tại `/tmp/cifs_nas_synology.keytab` này để đăng kí vào NAS Synology. Sau khi cấu hình xong, NAS đã có thể xác thực Kerberos service
ticket dành cho dịch vụ SMB, xem [hướng dẫn sau để cấu hình Kerberos trên Synology NAS](https://kb.synology.com/en-global/DSM/help/SMBService/smbservice_kerberos_setting?version=7).

> Lưu ý:
> - Keytab chứa thông tin xác thực của dịch vụ và cần được bảo vệ tương đương `ssh` private key. Không chia sẻ keytab công khai hoặc lưu trữ trong Git repository.
> - Việc chạy lại `ipa-getkeytab` với cùng service principal theo mặc định có thể khiến keytab đang được sử dụng mất hiệu lực.
> - Tính năng SMB authentication thông qua Kerberos khi Synology NAS join LDAP directory yêu cầu DSM 7.4 trở lên hoặc DSM Enterprise (PAS).

## Đặc biệt: Cấu hình Kerberos cho Windows

OK giờ bạn đã cấu hình Kerberos vào NAS (như tôi là sử dụng Synology) và hí hửng thử kết nối vào NAS bằng username/password đã có trên IdM, nhưng khi thử đăng nhập thì bị lỗi. Bạn sẽ phải cấu hình để Windows xác định được KDC địa chỉ ở đâu thì mới lấy được Kerberos ticket.

> Bạn có thể thắc mắc tại sao Synology đã cấu hình LDAP rồi mà vẫn phải cấu hình Kerberos trên Windows. Giải thích ngắn gọn cho câu chuyện này là:
>
> Thông thường, một ứng dụng có thể sử dụng username và password do người dùng cung cấp để thực hiện LDAP Bind tới Directory Server và xác thực người dùng.
>
> Tuy nhiên, khi truy cập SMB từ Windows, các cơ chế authentication phổ biến như NTLM và Kerberos không gửi trực tiếp password của người dùng tới SMB server. Vì vậy, NAS không thể đơn giản lấy password đó để thực hiện LDAP Bind như các ứng dụng thông thường.
> 
> Trong trường hợp này, chúng ta sẽ tận dụng Kerberos có sẵn trên IdM. Windows sẽ request một service ticket từ Kerberos KDC của IdM, sau đó gửi ticket này tới NAS khi truy cập SMB. NAS sử dụng keytab của dịch vụ để xác minh ticket và kiểm tra quyền truy cập thư mục dựa trên danh tính của người dùng.
>
> Như vậy, LDAP giúp NAS tra cứu thông tin user và group, Kerberos đảm nhiệm việc xác thực, còn quyền truy cập dữ liệu cụ thể sẽ được quyết định bởi ACL trên NAS.
>
> Cơ chế xác thực giữa Windows - NAS - IdM Kerberos sẽ trông như sau:
>
> ```mermaid
> sequenceDiagram
>     participant W as Windows
>     participant K as IdM KDC
>     participant N as Synology NAS
>     participant L as IdM LDAP
> 
>     W->>K: Request TGT
>     K-->>W: TGT
>     W->>K: Request CIFS service ticket
>     K-->>W: Service ticket
>     W->>N: SMB session with Kerberos ticket
>     N->>N: Validate ticket using keytab
>     N->>L: Resolve user and groups
>     L-->>N: Identity information
>     N->>N: Check share permissions
>     N-->>W: Allow or deny access
> ```

Để cấu hình Kerberos cho Windows, hãy chạy các lệnh sau trong Admin terminal (sửa thông tin theo server IdM) để thêm Realm vào Windows:

```powershell
ksetup /setrealm HAIVQ.LOCAL
ksetup /addkdc HAIVQ.LOCAL idm.haivq.local
ksetup /addkpasswd HAIVQ.LOCAL idm.haivq.local
```

Sau khi cấu hình xong Realm, theo [hướng dẫn của Microsoft](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/ksetup-addkdc), bạn sẽ phải **restart lại Windows** để đảm bảo Windows có thể sử dụng được Realm vừa tạo. Bây giờ bạn đã có thể dùng user trên IdM để đăng nhập vào server SMB.

Sau khi cài đặt xong, mở một cửa sổ terminal và login thử như sau:
```powershell
runas /netonly /user:haivq@HAIVQ.LOCAL powershell.exe
```

Khi cửa sổ PowerShell mới mở ra, chạy lệnh sau để kiểm tra có lấy được thông tin service Samba trên IdM:
```powershell
klist get cifs/nas.haivq.local
net view \\nas.haivq.local
```

> Lưu ý:
> - Khi kết nối tới SMB, user phải là `username@REALM` chứ không thể dùng mỗi `username`, ví dụ `haivq@HAIVQ.LOCAL`
> - Tôi mới thử trên Windows 11 Pro, chưa thử với bản Home. Nếu bạn gặp vấn đề với Windows 11 Home, vui lòng liên hệ với tôi để cập nhật bài blog này
> - Tôi chưa tìm ra cách để login Windows mà dùng Kerberos hay LDAP của IdM, nên hiện tại Realm được cấu hình chỉ có thể dùng để xác thực với SMB.

# Tổng kết

Đây là bài viết cuối trong chuỗi 3 bài viết tích hợp IdM. Mong bài viết của tôi có thể giúp bạn hiểu về sản phẩm IdM/FreeIPA và tận dụng tối đa giải pháp quản lý user và certificate tập trung.

- [Identity Management in Red Hat Enterprise Linux | Red Hat Documentation](https://access.redhat.com/products/red-hat-identity-management/) / [archive](https://web.archive.org/web/20261123063159/https://docs.redhat.com/en/documentation/identity_management_in_red_hat_enterprise_linux/10/plan-overview_of_idm_and_access_control_in_rhel)
  - [Request new certificates for a user, host, or service using IdM Web UI](https://docs.redhat.com/en/documentation/identity_management_in_red_hat_enterprise_linux/10/administer-managing_certificates_for_users_hosts_and_services_by_using_the_integrated_idm_ca#requesting-new-certificates-for-a-user-host-or-service-using-idm-web-ui)
  - [Request new certificates for a user, host, or service from IdM CA using certutil](https://docs.redhat.com/en/documentation/identity_management_in_red_hat_enterprise_linux/10/administer-managing_certificates_for_users_hosts_and_services_by_using_the_integrated_idm_ca#requesting-new-certificates-for-a-user-host-or-service-from-idm-ca-using-certutil)
- [Red Hat OpenShift Container Platform 4.22](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22)
  - [Installing the cert-manager Operator for Red Hat OpenShift](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/secure-cert_manager_operator_install_con)
  - [Injecting a custom CA certificate for the cert-manager Operator for Red Hat OpenShift](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/secure-cert_manager_proxy_support)
- [cert-manager documentation | JetStack](https://cert-manager.io/docs/)
  - [kubectl apply](https://cert-manager.io/docs/installation/kubectl/)
  - [HTTP01](https://cert-manager.io/docs/configuration/acme/http01/)
- [Synology Knowledge Center](https://kb.synology.com/en-global)
  - [Join a Domain/LDAP](https://kb.synology.com/en-global/DSM/help/DSM/AdminCenter/file_directory_service_join?version=7)
  - [Configure Domain/LDAP Settings](https://kb.synology.com/en-global/DSM/help/DSM/AdminCenter/file_directory_service_configuration?version=7)
  - [Kerberos Settings](https://kb.synology.com/en-global/DSM/help/SMBService/smbservice_kerberos_setting?version=7)
  - [How to let LDAP users access data via SMB](https://kb.synology.com/en-global/DSM/tutorial/smb_authentication_for_ldap_users)
- [Windows Server documentation](https://learn.microsoft.com/en-us/windows-server/)
  - [ksetup addkdc](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/ksetup-addkdc)