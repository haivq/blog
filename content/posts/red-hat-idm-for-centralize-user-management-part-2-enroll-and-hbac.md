---
title: "Red Hat Identity Management (IdM/FreeIPA) trong Homelab - Phần 2: Đăng kí máy và cài đặt phân quyền cho người dùng"
author: "Aperture"
date: 2026-12-12T15:00:00+07:00
categories:
  - HBAC
  - IdM
  - Red Hat
  - RHEL
  - FreeIPA
  - Day 2
  - Experience
  - Operation
tags:
  - hbac
  - sudo
  - auth
  - idm
  - ipa
  - free-ipa
  - 389-ds
  - redhat
  - rhel
  - operation
  - day-2
# cover: "/posts/red-hat-idm-for-centralize-user-management-part-2-day-2/cover.png"
# images:
#   - "/posts/red-hat-idm-for-centralize-user-management-part-2-day-2/cover.png"
---

# Tiếp tục câu chuyện

Vậy là ở [phần 1](/posts/red-hat-idm-for-centralize-user-management-part-1-installation), tôi đã hướng dẫn bạn cài đặt nhanh một server IdM lên hạ tầng homelab với mục tiêu lấy nó làm server quản lý user tập trung cho các máy chủ lẫn dịch vụ. Nội dung bài viết này sẽ tập trung vào việc vận hành IdM, với 2 chủ đề đầu tiên là cấu hình đăng ký máy vào IdM và thiết lập quyền truy cập máy thông qua HBAC.

> Note: Tiếp theo bài viết trước, tôi sẽ lấy giả định các domain, realm và server đã tạo là:
>
> - Server hostname: `idm.haivq.local`
> - Domain: `haivq.local`
> - Realm: `HAIVQ.LOCAL`

# Chủ đề 1: Enroll host vào IdM

## Cấu hình trước khi cài đặt

Yêu cầu về phía client sẽ không nhiều như phía server. Tham khảo những yêu cầu dưới đây:

  - Bất kì bản Linux nào cài đặt được `ipa-client`, tức không chỉ RHEL hay [Fedora](https://packages.fedoraproject.org/pkgs/freeipa/freeipa-client/) mà còn có [Ubuntu](https://manpages.ubuntu.com/manpages/resolute/man1/ipa-client-install.1.html) hay [Debian](https://manpages.debian.org/unstable/freeipa-client/ipa-client-install.1.en.html).
  - Kết nối tới DNS server tập trung, cùng DNS server mà IdM server đã kết nối tới, để `ipa-client` tự động phát hiện server IdM.
  - Mở các cổng để kết nối tới IdM server, tương ứng với các port đã mở của IdM Server. Nếu bạn đặt rule `firewalld` hay firewall rule ở các thiết bị firewall khác để chặn egress traffic ở các cổng này, vui lòng điều chỉnh:
    - 80, 443 - TCP: Kết nối tới API cho IdM
    - 389, 636 - TCP: Kết nối tới LDAP 
    - 88, 464 - TCP/UDP: Kết nối tới Kerberos

## Lưu ý về hostname của client

Trong trường hợp enroll máy vào IdM, việc có hostname không chỉ có tác dụng để phân biệt/quản lý/tiện lợi, mà IdM còn yêu cầu hostname phải là unique để định danh. Việc để 2 máy (với 2 IP khác nhau) mà để trùng 1 hostname, thì IdM sẽ coi cả hai là một và có thể gây ra những trục trặc không đáng có. Vậy nên trước khi cài đặt, tôi cũng kiểm tra và sửa (nếu cần) hostname của server trước, và tạo 2 record `A` và `PTR` tương ứng. Giả sử tôi đặt hostname của máy là `home-server-2.haivq.local` ở IP `192.168.1.47`, lúc này tôi sẽ tạo 2 record `A` và `PTR` như sau:

```
home-server-2.haivq.local A 192.168.1.47
47.1.168.192.in-addr.arpa PTR home-server-2.haivq.local
```

> Note: IdM sẽ yêu cầu hostname phải là FQDN, giả sử như tên server là `home-server-2` thì bắt buộc tên phải là `home-server-2.haivq.local` chứ không thể cụt lủn mỗi tên server.

### Cài đặt package

Dùng lệnh sau để cài đặt `ipa-client`

```bash
# Cho RHEL
sudo yum install ipa-client

# Cho Fedora/CentOS
sudo yum install freeipa-client

# Cho Debian/Ubuntu
sudo apt-get install freeipa-client
```

### Enroll máy vào IdM

Sau khi cài đặt xong `ipa-client`, bắt đầu enroll máy vào trong IdM bằng lệnh sau:

```bash
sudo ipa-client-install --mkhomedir
```

Nếu bạn đã config DNS chuẩn, thì `ipa-client` sẽ tự động nhận ra các máy IdM. Nội dung như sau sẽ hiện ra:

```
Client hostname: home-server-2.haivq.local
Realm: HAIVQ.LOCAL
DNS Domain: haivq.local
IPA Server: idm.haivq.local
BaseDN: dc=haivq,dc=local

Continue to configure the system with these values? [no]:
```

Nếu các thông tin này đã chuẩn xác, gõ `yes`. Lúc này installer sẽ đòi password để enroll máy. Bạn có thể dùng account `admin` để enroll máy:

```
User authorized to enroll computers: admin
Password for admin@HAIVQ.LOCAL:
```

Sau khi nhập xong, đợi một lúc cho installer hoàn thành công việc của mình. Vậy là bạn đã enroll thành công một máy RHEL lên IdM, và bạn có thể lên giao diện của IdM và truy cập **Identity > Hosts** để xem danh sách máy.

# Chủ đề 2: Access control trên IdM

Vậy là bạn đã enroll được một vài máy vào IdM rồi. Nếu bạn đã thử táy máy và tạo một user và thử đăng nhập thông qua `ssh`, trong trường hợp bạn chưa tắt HBAC rule `allow_all` đi thì chắc bạn cũng đã hiểu rằng giờ đây 1 user có thể đăng nhập vào tất cả các máy với IdM làm người trung gian. Giờ việc tiếp theo cần phải xử lý chính là cấu hình phân quyền cho người dùng, để đảm bảo một người không bị cấp quá nhiều quyền, tạo cơ hội cho họ chọc ngoáy phá phách hay tạo vector cho hacker tấn công.

Để phân quyền truy cập vào host, chúng ta sẽ dựa vào tính năng [Host-based access control (HBAC) rule](https://docs.redhat.com/en/documentation/identity_management_in_red_hat_enterprise_linux/10/administer-configuring_host_based_access_control_rules). Về cơ bản một HBAC rule sẽ hiểu như sau:

```mermaid
---
title: "HBAC Rule"
---
flowchart LR
    users["`User/User Group
*Ví dụ: user **haivq**, group **homelabmembers***`"]

    service("`Service/Service Group
*Ví dụ: **sshd**, **cockpit**, **ftp***`")

    hosts(["`Host/Host Group
*Ví dụ: Host **home-server-1**, host group **jellyfin-servers***`"])

    users -->|được phép dùng| service
    service -->|để đăng nhập vào| hosts
```

Nhưng quyền truy cập thôi thì không đủ, một user nhiều khi sẽ cần phải được cấp quyền `sudo` nữa thì họ mới chạy được các công việc như `chmod`, `chown`, `systemctl`, vân vân. Để phục vụ mục đích này, IdM cũng cung cấp tính năng `sudo` rule. Về ý tưởng sẽ gần như HBAC rule ở trên:

```mermaid
---
title: "sudo rule"
---
flowchart LR
    users["`User/User Group
*Ví dụ: user **haivq**, group **homelabmembers***`"]

    hosts(["`Host/Host Group
*Ví dụ: host **home-server-1**, host group **jellyfin-servers***`"])

    commands["`Sudo Command/Command Group
*Ví dụ: **/usr/bin/systemctl**, **/usr/bin/journalctl***`"]

    runas("`RunAs User/Group
*Ví dụ: **root**, **postgres**, **jellyfin***`")

    users -->|trên các máy| hosts
    hosts -->|được phép thực thi| commands
    commands -->|dưới danh tính của| runas
```

## Khởi tạo Host Group và User Group

### Ví dụ môi trường

Như mô tả ở trên, ta có thể hoàn toàn phân quyền trực tiếp cho 1 user truy cập vào một loạt máy, nhưng để dễ quản lý, ta sẽ nhóm các user và host lại thành các nhóm, và HBAC/`sudo` rule sẽ là chất keo để liên kết chúng lại với nhau. Để dễ liên tưởng tôi sẽ lấy ví dụ đơn giản như sau:

**Về phía user:**
- Group `sys-admins` là System admin, có quyền truy cập mọi server
- Group `db-admins` là Database admin, chuyên trách quản lý và tối ưu database
- Group `app-devs` là App Developer, chủ yếu là dev apps
- Group `app-lead-devs` cũng là App Developer nhưng có quyền access vào production để thao tác

**Về phía server:**
- Host Group `dev-servers` gồm tất cả server dev, tức là bao gồm database, apps, redis và rabbitmq
- Host Group `prod-postgres-servers`, `prod-rabbit-servers`, `prod-redis-servers`, `prod-lb-servers` và `prod-app-servers` là các host group chứa server production, bao gồm tất cả server tương ứng với tên nhóm.

Ta có thể phân chia như sau:
- Tất cả mọi người đều có thể truy cập các server `dev-servers`.
- Group `sys-admins` có toàn quyền truy cập và chạy tất cả các lệnh tất cả các server.
- Group `db-admins` có thể truy cập vào `prod-postgres-servers` và `prod-redis-servers`, được phép sử dụng `systemctl` dưới quyền `root` để quản lý các database service tương ứng, cũng như sử dụng `psql` dưới quyền `postgres` và `redis-cli` dưới quyền `redis`.
- Group `app-lead-devs` được truy cập vào `prod-app-servers` và `prod-rabbit-servers` và tương tác với `systemctl` để deploy, restart app và check status của app nếu cần

Cần để ý rằng, các group trong IdM có thể kế thừa nhau. Thiết kế như vậy sẽ giúp cho các user không chỉ kế thừa quyền truy cập từ group con mà còn kế thừa cả quyền của group cha. Vì vậy để thiết kế chuẩn ta sẽ tạo group như sau:

- Tạo group `app-lead-devs` sẽ là group con của `app-devs`, thừa kế toàn bộ quyền của group cha.
- Thêm 1 group cha lớn tên là `project-members`, chứa toàn bộ các group `sys-admins`, `db-admins`, `app-devs`. Không cần phải chứa `app-lead-devs` nữa vì group này đã là con của `app-devs`.

Tương tự về phía host group, ta tạo thêm 2 group sau cho dễ quản lý:

- Host Group `prod-servers` nhằm ám chỉ toàn bộ server production, sẽ chứa toàn bộ các host group production đã tạo ở trên.
- Host Group `project-servers` sẽ chứa `dev-servers` và `prod-servers`, tức toàn bộ server trong project.

### Thiết lập HBAC và `sudo` rule

Đầu tiên ta phải tạo trước các HBAC Service Groups.

| HBAC Service Group | HBAC Service |
|---|---|
| `common` | `cockpit`, `sshd` |
| `admin` | `sudo`, `sudo-i` |

Sau đó ta cần thêm các `sudo` command group tương ứng:

| Sudo Command Group | Sudo Command |
|---|---|
| `postgres-service-commands` | `/usr/bin/systemctl start postgresql.service` |
| | `/usr/bin/systemctl stop postgresql.service` |
| | `/usr/bin/systemctl restart postgresql.service` |
| | `/usr/bin/systemctl reload postgresql.service` |
| | `/usr/bin/systemctl --no-pager status postgresql.service` |
| `postgres-admin-commands` | `/usr/bin/psql` |
| `redis-service-commands` | `/usr/bin/systemctl start redis.service` |
| | `/usr/bin/systemctl stop redis.service` |
| | `/usr/bin/systemctl restart redis.service` |
| | `/usr/bin/systemctl --no-pager status redis.service` |
| `redis-admin-commands` | `/usr/bin/redis-cli` |
| `rabbitmq-service-commands` | `/usr/bin/systemctl start rabbitmq-server.service` |
| | `/usr/bin/systemctl stop rabbitmq-server.service` |
| | `/usr/bin/systemctl restart rabbitmq-server.service` |
| | `/usr/bin/systemctl --no-pager status rabbitmq-server.service` |
| `app-service-commands` | `/usr/bin/systemctl start myapp.service` |
| | `/usr/bin/systemctl stop myapp.service` |
| | `/usr/bin/systemctl restart myapp.service` |
| | `/usr/bin/systemctl --no-pager status myapp.service` |
| `app-deploy-commands` | `/usr/local/bin/deploy-myapp.sh` |

> Lưu ý: Khi khai báo Sudo Command trong IdM, ta cần sử dụng đường dẫn đầy đủ tới executable, ví dụ `/usr/bin/psql`. Khi sử dụng, người dùng vẫn có thể chạy `sudo -u postgres psql` nếu `sudo` phân giải được executable tương ứng thông qua biến môi trường `PATH`.

Lúc này ta có thể tạo các rule HBAC như sau:

| Tên                                           | User group        | Host group                                    | Service group     |
|-----------------------------------------------|-------------------|-----------------------------------------------|-------------------|
| `allow_project_members_access_dev_servers`    | `project-members` | `dev-servers`                                 | `common`, `admin` |
| `allow_sys_admins_access_all_servers`         | `sys-admins`      | `project-servers`                             | `common`, `admin` |
| `allow_db_admins_access_prod_db_servers`      | `db-admins`       | `prod-postgres-servers`, `prod-redis-servers` | `common`, `admin` |
| `allow_app_lead_devs_access_prod_app_servers` | `app-lead-devs`   | `prod-app-servers`, `prod-rabbit-servers`     | `common`, `admin` |

Tương tự, ta cũng sẽ setup các `sudo` rule:

| Tên Sudo Rule | User Group | Host Group | Sudo Command Group | RunAs User |
|---|---|---|---|---|
| `allow_project_members_sudo_dev_servers` | `project-members` | `dev-servers` | ALL | ALL |
| `allow_sys_admins_sudo_all_servers` | `sys-admins` | `project-servers` | ALL | ALL |
| `allow_db_admins_manage_postgres_service` | `db-admins` | `prod-postgres-servers` | `postgres-service-commands` | `root` |
| `allow_db_admins_manage_postgres` | `db-admins` | `prod-postgres-servers` | `postgres-admin-commands` | `postgres` |
| `allow_db_admins_manage_redis_service` | `db-admins` | `prod-redis-servers` | `redis-service-commands` | `root` |
| `allow_db_admins_manage_redis` | `db-admins` | `prod-redis-servers` | `redis-admin-commands` | `redis` |
| `allow_app_lead_devs_manage_rabbitmq` | `app-lead-devs` | `prod-rabbit-servers` | `rabbitmq-service-commands` | `root` |
| `allow_app_lead_devs_manage_app_service` | `app-lead-devs` | `prod-app-servers` | `app-service-commands` | `root` |
| `allow_app_lead_devs_deploy_app` | `app-lead-devs` | `prod-app-servers` | `app-deploy-commands` | `appuser` |

Bằng cách này ta có thể đảm bảo rằng một user ngẫu nhiên sẽ không thể tự dưng `ssh` vào bất kì server nào và chọc phá hệ thống, hay một app developer intern có thể `ssh` vào database production để drop mất schema trong PostgreSQL. Như bạn thấy, cấu hình đảm bảo *least privilege* đau đầu vô cùng. Có lẽ tôi đang hơi vượt quá phạm vi cấu hình homelab rồi thì phải...

{{< figure 
    src="/posts/red-hat-idm-for-centralize-user-management-part-2-enroll-and-hbac/complex.webp"
    position="center"
    alt="Đau đầu để cấu hình phân quyền"
    caption="Đau đầu để cấu hình phân quyền" >}}

Để tránh bài viết trở nên dài dòng, bạn vui lòng đọc tài liệu sau để tạo các đối tượng trong bài viết trên UI cho dễ:
  - Tạo user: [Manage user accounts using the IdM Web UI](https://docs.redhat.com/en/documentation/identity_management_in_red_hat_enterprise_linux/10/administer-managing_user_accounts_using_the_idm_web_ui#adding-users-in-the-web-ui)
  - Tạo user group: [Manage user groups in IdM Web UI](https://docs.redhat.com/en/documentation/identity_management_in_red_hat_enterprise_linux/10/administer-managing_user_groups_in_idm_web_ui#adding-a-user-group-using-idm-web-ui)
  - Tạo host group: [Manage host groups using the IdM Web UI](https://docs.redhat.com/en/documentation/identity_management_in_red_hat_enterprise_linux/10/administer-managing_host_groups_using_the_idm_web_ui#creating-host-groups-in-the-idm-web-ui)
  - Tạo HBAC rule: [Configure host-based access control by using the IdM Web UI](https://docs.redhat.com/en/documentation/identity_management_in_red_hat_enterprise_linux/10/administer-configuring_hbac_rules_in_an_idm_domain_using_the_webui#creating-hbac-rules-in-the-idm-webui)
  - Quản lý `sudo` rule: [Manage sudo rules in IdM](https://docs.redhat.com/en/documentation/identity_management_in_red_hat_enterprise_linux/10/administer-manage_sudo_rules_in_idm)

## Kiểm tra kết quả phân quyền

Sau khi tạo xong HBAC rule và `sudo` rule, ta có thể kiểm tra phân quyền đã chính xác hay chưa thông qua `ipa hbactest`. Theo như mong muốn ban đầu, kết quả phân quyền sẽ được minh hoạ theo bảng sau:

| User Group | Dev | Prod DB | Prod App | Prod RabbitMQ | Prod LB |
|---|:---:|:---:|:---:|:---:|:---:|
| `sys-admins` | ✅ | ✅ | ✅ | ✅ | ✅ |
| `db-admins` | ✅ | ✅ | ❌ | ❌ | ❌ |
| `app-devs` | ✅ | ❌ | ❌ | ❌ | ❌ |
| `app-lead-devs` | ✅ | ❌ | ✅ | ✅ | ❌ |

Trước khi kiểm tra phân quyền, nếu bạn chưa tắt rule HBAC `allow_all`, hãy tắt rule này trước:
```bash
ipa hbacrule-disable allow_all
```

Ví dụ, để kiểm tra `dev-01` truy cập được `prod-db-server-01.haivq.local` bằng `ssh` hay không, ta sẽ test như sau:

```bash
$ ipa hbactest \
  --user=dev-01 \
  --host=prod-db-server-01.haivq.local \
  --service=sshd
Access granted: False
```

Test thêm trường hợp `sysadmin-01` truy cập được `prod-app-server-01.haivq.local` bằng `cockpit` hay không:

```bash
$ ipa hbactest \
  --user=sysadmin-01 \
  --host=prod-app-server-01.haivq.local \
  --service=cockpit
Access granted: True
```

Test trường hợp `sysadmin-01` có `sudo` được trên `prod-app-server-01.haivq.local` hay không:
```bash
$ ipa hbactest \
  --user=sysadmin-01 \
  --host=prod-app-server-01.haivq.local \
  --service=sudo
Access granted: True
```

Tuy nhiên việc test `sudo` như trên chỉ đảm bảo rằng user `sysadmin-01` có thể chạy `sudo` thôi chứ không kiểm tra được họ được dùng command nào với sudo. Để kiểm tra cụ thể, `ssh` vào máy `prod-app-server-01.haivq.local` và chạy lệnh sau để kiểm tra:

```bash
sudo -l
```

# Tổng kết phần 2

Thông qua bài viết này, mong là bạn đã hiểu phần nào về đăng kí máy và phân quyền tài khoản trên IdM. [Phần tiếp theo](/posts/red-hat-idm-for-centralize-user-management-part-3-certification-and-auth) tôi sẽ đề cập tới các chủ đề sau:

- Quản lý certificate tập trung
- Tích hợp đăng nhập sử dụng LDAP và Kerberos cho các ứng dụng ngoại vi

# Tài liệu tham khảo

- [Identity Management in Red Hat Enterprise Linux | Red Hat Documentation](https://access.redhat.com/products/red-hat-identity-management/) / [archive](https://web.archive.org/web/20261123063159/https://docs.redhat.com/en/documentation/identity_management_in_red_hat_enterprise_linux/10/plan-overview_of_idm_and_access_control_in_rhel)
  - [Prepare the system for IdM client installation](https://docs.redhat.com/en/documentation/identity_management_in_red_hat_enterprise_linux/10/install-preparing_the_system_for_idm_client_installation) 
  - [Configure host-based access control rules](https://docs.redhat.com/en/documentation/identity_management_in_red_hat_enterprise_linux/10/administer-configuring_host_based_access_control_rules)
  - [Manage user accounts using the IdM Web UI](https://docs.redhat.com/en/documentation/identity_management_in_red_hat_enterprise_linux/10/administer-managing_user_accounts_using_the_idm_web_ui#adding-users-in-the-web-ui)
  - [Manage user groups in IdM Web UI](https://docs.redhat.com/en/documentation/identity_management_in_red_hat_enterprise_linux/10/administer-managing_user_groups_in_idm_web_ui#adding-a-user-group-using-idm-web-ui)
  - [Manage host groups using the IdM Web UI](https://docs.redhat.com/en/documentation/identity_management_in_red_hat_enterprise_linux/10/administer-managing_host_groups_using_the_idm_web_ui#creating-host-groups-in-the-idm-web-ui)
  - [Configure host-based access control by using the IdM Web UI](https://docs.redhat.com/en/documentation/identity_management_in_red_hat_enterprise_linux/10/administer-configuring_hbac_rules_in_an_idm_domain_using_the_webui#creating-hbac-rules-in-the-idm-webui)
  - [Manage sudo rules in IdM](https://docs.redhat.com/en/documentation/identity_management_in_red_hat_enterprise_linux/10/administer-manage_sudo_rules_in_idm)

