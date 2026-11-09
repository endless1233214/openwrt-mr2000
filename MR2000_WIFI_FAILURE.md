# MR2000 ath11k Wi-Fi failure

## Observed failure (2026-11-08)

After extended uptime, both AP radios disappeared while routing and Ethernet
continued working.  `hostapd` remained present, but the ath11k control path
returned `-108` (`ESHUTDOWN`) for WMI operations, including peer deletion,
key installation, statistics, beacon updates, and queue flushing.  A wireless
reload could not recreate either AP and failed with `Cannot send after socket
shutdown`.  A full reboot restored both radios immediately.

Temperatures after recovery were normal (about 50-53 C), memory pressure was
not present, and the Ethernet/data plane remained responsive.  This rules out
DNS, DHCP, RF-channel selection, and general CPU or memory exhaustion as the
proximate cause.

## Current root-cause assessment

The MR2000 uses the legacy Qualcomm firmware bundle
`WLAN.HK.2.7.0.1-01744-QCAHKSWPL_SILICONZ-1` for both IPQ5018 and QCN6122.
OpenWrt qualcommax has open reports with the same peer-management failure,
remoteproc recovery failure, queue-flush warnings, `-108` WMI cascade, and
radio loss.  Association/reassociation storms from low-end IoT clients are a
known trigger in at least one reproducible report.  This matches the Tapo
camera history on this installation, but the first firmware assertion from
the next event is still required to identify the exact trigger conclusively.

The OpenWrt ath11k `flush_sta` fix is already present in v25.12.5, so simply
adding that patch is not a fix for this installation.  The remaining leading
suspect is the closed Qualcomm 2.7 firmware's peer-control/recovery behavior,
possibly exposed by repeated client authentication or peer teardown.

## Containment and evidence capture

The image overlay installs `/usr/sbin/wifi-ath11k-watchdog`.  Cron runs it once
per minute.  It requires three consecutive missing-radio checks, forwards the
last 250 kernel and system-log lines to the configured remote syslog target,
attempts one `wifi reload`, and reboots only if the expected AP interfaces do
not return after 30 seconds.

The next captured event should be checked for:

- the first `fatal error received` / remoteproc assertion, before `-108` noise;
- the client MAC and hostapd operation immediately preceding that assertion;
- `wal_peer_control` or transmit-queue assertions;
- a remoteproc restart timeout (`-110`);
- whether only the IPQ5018 user PD fails first and cascades into QCN6122.

Upstream references:

- OpenWrt issue #14181, reproducible IoT association-triggered ath11k crash.
- OpenWrt issue #13726, spontaneous ath11k firmware crash after uptime.
- OpenWrt pull request #20293, transmit-queue flushing fix already merged and
  included in v25.12.5.
