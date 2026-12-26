# Evidence and timeline

[Project overview](README.md) · [Jump to screenshots](#screenshots) · [Recovered SSH records](ssh-events.csv)

I used my AWS lab captures to reconstruct the timeline. Times below are UTC. Approximate times come from the sequence of captures. The exhibit numbers refer to my private lab portfolio.

| Date and time | What I observed or did | Evidence |
| --- | --- | --- |
| Dec 4, 23:42–23:43 | CloudWatch showed accepted connections during the controlled network test. | 054 |
| Dec 4, 23:44:22–23:44:24 | Ubuntu logged ten invalid test users. Each attempt ended before authentication. | 052–053, 060 |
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

The 68 files in the source archive matched its SHA-256 manifest before cropping. The supplemental outbound view was separate. The checks establish that the archived files matched the manifest. They do not verify the contents of the entire disk. The excerpts retain private lab addresses for comparison. I excluded AWS account and resource IDs, Terraform state and disk contents.

## Screenshots

### 1. Compare the live and recovered SSH logs

**Live log · Exhibit 053.** The first line shows the connection closing for `fakeuser1` on port `51870`. The last entry records my own search command. I excluded it from the attempt count.

![Live SSH log with nine complete pairs and one connection closure](screenshots/01-live-log.png)

**Recovered log · Exhibit 060.** The first two lines share process ID `14284` and port `51870`. They show the invalid user and the closure about 2.3 milliseconds later. I used the same pairing for the other nine accounts in the [event table](ssh-events.csv).

![Recovered authentication log showing ten invalid users and ten pre-authentication closures](screenshots/06-recovered-log.png)

### 2. Check isolation and preserve evidence

**Inbound and outbound · Exhibit 057 and supplemental capture.** Both rule tables were empty when I inspected the isolation group. The screenshots document the configuration at that point in time.

![Inbound rules table with no entries](screenshots/02-inbound.png)

![Outbound rules table with no entries](screenshots/03-outbound.png)

**Snapshot · Exhibit 058.** The console shows an 8 GiB snapshot at 100% completion. The displayed start time of 19:35:57 EST corresponds to 00:35:57 UTC the next day.

![EBS snapshot size, status and local start time](screenshots/04-snapshot.png)

**Mount check · Exhibit 059.** Before reading the recovered log, I checked the active mount options. The output shows `ro` and `norecovery`, confirming read-only access with journal replay disabled.

![Requested and effective mount options for the evidence volume](screenshots/05-read-only-mount.png)

### 3. Verify the replacement separately

**Provisioning · Exhibits 061 and 063.** Terraform reported one addition. In a separate session, I checked the account and private address of the replacement. I used that address for both network tests.

![Terraform apply summary showing one addition and no changes or deletions](screenshots/07-terraform.png)

![Ubuntu session on the replacement instance](screenshots/08-replacement.png)

**Service tests · Exhibits 064 and 065.** The expected response body came back on TCP 8080. TCP 3306 timed out from the same host. These tests cover one service and one restricted port.

![Successful response from the recovery page](screenshots/09-http.png)

![Timed out connection to TCP 3306](screenshots/10-timeout.png)
