Welcome to the pto3-trace wiki!

## Mapping Conditions to Tracebox modifications

| Tracebox modification       | PTO condition            |
| --------------------------- | ------------------------ |
| `IP::DiffServicesCP`        | `dscp.modified`          |
| `IP::ECN`                   | `ecn.ip_modified`        |
| `TCP::SeqNumber`            | `tcp.seq.modified`       |
| `TCP::AckNumber`            | `tcp.ack.modified`       |
| `TCP::UrgentPtr`            | `tcp.urg.modified`       |
| `TCP::Flags`                | `tcp.flags.modified` and/or `ecn.tcp_modified` |
| `TCP::O::MSS`               | `tcp.mss.modified`       |
| `TCP::O::WSOPT-WindowScale` | `tcp.wsopt.modified`     |
| `TCP::O::TSOPT-TimeStampOption`| `tcp.tsopt.modified`     |

### Conditions still to be mapped

-     21264366 TCP::O::SACKPermitted
-     5460040 IP::Length
-     1960762 TCP::Offset
-      489556 IP::ID
-       75071 TCP::Window
-        9644 TCP::SPort
-        8313 IP::Flags
-        4143 TCP::Reserved
-        3403 TCP::O::TCPAuthenticationOption
-        3172 TCP::O::Echo
-        3138 TCP::O::CC
-        2465 TCP::O::CC.ECHO
-        1335 TCP::O::MD5SignatureOption
-        1230 TCP::O::CC.NEW
-        1088 TCP::O::Quick-StartResponse
-        1055 TCP::O::EchoReply
-        1037 TCP::O::PartialOrderConnectionPermitted
-        1028 TCP::O::TCPAlternateChecksumRequest
-         940 TCP::O::SACK
-         903 TCP::O::SNAP
-         864 TCP::O::(null)
-         828 TCP::O::UserTimeoutOption
-         682 TCP::O::TrailerChecksumOption
-         677 TCP::O::SCPSCapabilities
-         660 TCP::O::TCPAlternateChecksumData
-         647 TCP::O::PartialOrderServiceProfile
-         587 TCP::O::SelectiveNegativeAck
-         526 TCP::O::RecordBoundaries
-         525 TCP::O::MultipathTCP
-         458 TCP::O::CorruptionExperienced