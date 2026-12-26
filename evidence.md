# Evidence and timeline

[Project overview](README.md) · [Recovered SSH records](ssh-events.csv)

I used my AWS lab captures to reconstruct the timeline. Times below are UTC. Approximate times come from the sequence of captures. The exhibit numbers refer to my private lab portfolio.

| Date and time | What I observed or did | Evidence |
| --- | --- | --- |
| Dec 4, 23:42–23:43 | CloudWatch showed accepted connections during the controlled network test. | 054 |
| Dec 4, 23:44:22–23:44:24 | Ubuntu logged ten invalid test users. Each attempt ended before authentication. | 052–053 |
| After the test | I applied an isolation security group to the original instance. I checked the inbound and outbound rule lists separately. Both were empty. | 057 and a second outbound-rule capture |
| Dec 5, 00:35:57 | I started an EBS snapshot of the original root disk. The snapshot subsequently reached 100% and showed Completed. | 058 |
| After the snapshot | I mounted a separate volume read-only and found the earlier login records in the copy. | 059–060 |
| Dec 5, around 01:27 | Terraform provisioned a new EC2 instance. The original was retained. | 061–062 |
| After deployment | I checked the replacement through the jump host, tested HTTP access and checked a restricted port. | 063–065 |

## What I verified on the copy

| Field | Observed value |
| --- | --- |
| Filesystem | `ext4` |
| Requested mount options | `ro,noload` |
| Options reported by the mount check | `ro,relatime,norecovery` |
| Log on the mounted copy | `/mnt/evidence/var/log/auth.log` |
| Distinct test accounts | 10 |

The CSV transcribes selected fields from the recovered SSH log at one-second precision. I omitted host addresses and process identifiers. The original log view begins partway through the first connection. The recovered copy includes the invalid-user entry for that connection.

## What I would check before declaring a full recovery

- The HTTP response established that the test endpoint worked. I would also compare application data and run a functional transaction for a production service.
- The timeout on TCP 3306 was consistent with the security group. A timeout alone cannot establish the cause.
- The replacement used an encrypted root volume. The original application disk was unencrypted. My separate encrypted backup exercise used a different volume.

The repository contains selected transcriptions from an academic simulation. I excluded the AWS account identifiers, Terraform state, original disk contents and unredacted console captures.
