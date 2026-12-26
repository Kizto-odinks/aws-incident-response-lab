# AWS incident response and EC2 recovery

**Kizto Odinamkpa** · Essex County College · December 2026

I investigated **10 failed SSH logins** in a controlled AWS lab. I kept the original EC2 instance isolated, recovered the authentication records from a read-only copy of its disk and provisioned a separate private instance with Terraform. The replacement served the test page on TCP 8080.

[See the screenshots](evidence.md#screenshots) · [Review the investigation timeline](evidence.md) · [Inspect the 10 recovered events](ssh-events.csv)

## How I separated recovery from investigation

```mermaid
flowchart TD
    A["Web server and SSH jump host"] -->|"Controlled traffic"| B["Original private EC2 instance"]
    B -->|"Isolate and preserve"| C["EBS snapshot of root volume"]
    C --> D["Read-only copy of authentication logs"]
    E["Terraform"] --> F["New private EC2 instance"]
    A -->|"Verify SSH and HTTP"| F
```

The diagram summarizes the lab sequence. The original instance received the test traffic before I isolated it.

## What the logs showed

VPC Flow Logs in CloudWatch showed network activity. To check whether a login succeeded, I looked at the SSH service records in Ubuntu’s `auth.log`. I grouped each invalid-user record with the connection closure that followed it. Counting both lines separately would inflate the number of attempts.

All 19 SSH service lines visible in the live capture also appear in the disk copy. The copy contains one additional line that shows the start of the first attempt. Here are three examples from December 4, 2026.

| UTC | Test account | Source port | Live log | Recovered log |
| --- | --- | ---: | --- | --- |
| 23:44:22 | fakeuser2 | 51874 | Invalid user | Invalid user |
| 23:44:23 | fakeuser5 | 54284 | Invalid user | Invalid user |
| 23:44:24 | fakeuser10 | 54324 | Invalid user | Invalid user |

![The mount check shows ext4 mounted read-only with journal replay disabled](screenshots/05-read-only-mount.png)

## How I tested the replacement

| Check | Observed result |
| --- | --- |
| Terraform recovery plan applied | One resource added, zero changed and zero destroyed. |
| SSH through the jump host | The remote session returned the Ubuntu account and the replacement’s private address. |
| HTTP on TCP 8080 | The replacement returned the recovery test page. |
| TCP 3306 | The connection timed out. The application security group allowed only ports 22 and 8080 from the web tier. |
| S3 permissions on the web host | The instance role downloaded a known object. Listing the same bucket returned `AccessDenied`. |

## Scope and follow-up

The lab established failed authentication attempts and successful recovery of a test endpoint. I found no evidence of a successful compromise. A full application and data restore would require separate checks.

For a second run, I would add a repeatable health check and rerun the four unresolved Checkov checks from the infrastructure exercise.
