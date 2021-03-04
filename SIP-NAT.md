# SIP NAT Traversal

If you have deployed FreeSWITCH behind a NAT Gateway, you need to configure the other side to allow SIP NAT Traversal

Here's a [good article](https://voipstudio.com/blog/sip-nat-traversal/) describing the problem of SIP and NAT traversal and how it is overcome.

Below is a list of different vendors with details about how to set up SIP NAT traversal.

## Oracle Enterprise Session Border Controller ACLI

### Symmetric Latching Configuration

[Official Documentation](https://docs.oracle.com/cd/E95619_01/html/esbc_ecz810_configuration/GUID-8BE2B74E-D71F-430A-AFCF-DA2ACA16FD08.htm#GUID-8BE2B74E-D71F-430A-AFCF-DA2ACA16FD08)

> Symmetric latching, or forced HNT, ensures that symmetric RTP/RTCP is used for a SIP endpoint. Symmetric RTP/RTCP means that the IP address and port pair used by an outbound RTP/RTCP flow is reused for the inbound flow. The IP address and port are learned when the initial RTP/RTCP flow is received by the Oracle® Enterprise Session Border Controller. The flow's source address and port are latched onto and used as the destination for the RTP/RTCP sourced by the other side of the call. The IP address and port in the c line and m line respectively in the SDP message are ignored.

> If your network is configured with nested realms in order to separate signalling from media, make sure that the symmetric latching feature is enabled on the signaling realm.

![Oracle Symmetric Latching][/images/oracle_symmetric_latching.png]

## Asterisk

[Official Documentation](https://www.voip-info.org/asterisk-sip-nat/)





