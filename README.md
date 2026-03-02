# CyberQuest-Challenge
My Documentation of how I solved CyberQuest Challenge 2026.
[How I solved the challenge for some questions – Step‑by‑Step]
  1. I have installed WIRESHARK and downloaded the pcap files.
  2. Opened the files in Wireshark and quickly performed a sanity check.
      #  Activity noticed in some of the files:
            a. HMI2PLC.pcap - ENIP traffic between the SCADA HMI (10.1.10.20) and the PLC (10.1.10.130).
            b. web_recon.pcap - HTTP probing from a remote workstation (10.1.10.33) to the HMI web‑server (10.1.10.130).
            c. hmi_web_recon.pcap - Same workstation interacting with the HMI UI (pages, logs, etc.).
  3. Apply a filter tcp.dstport == 80 to isolate HTTP traffic.
  4. Generate endpoint statistics → identify which IPs send/receive the most HTTP packets.
  5. Inspect individual flows for the top candidates (10.1.10.13, .27, .29, .15, .16, .130).
  6. Count packets per host (via Statistics → Conversations or tshark -z conv,tcp).
  7. Compare patterns – hosts with a single request/response pair vs. the HMI with many.
  8. Cross‑reference ARP data to verify the scanner’s IP (10.1.10.33).
  9. Matching the two hosts that share the same minimal‑HTTP pattern and packet count → 10.1.10.13 & 10.1.10.29.


[Short‑hand recap of what I did for certain questions:]
1. Wireshark GUI (opened the file) – loaded the capture to see the overall traffic.
2. Display filter in Wireshark: tcp.dstport == 80 - all packets headed to port 80 (HTTP).
3. Got a list of every host that answered an HTTP request.
4. Statistics → Endpoints → IPv4 (or tshark -z endpoints,ipv4) still limited to port 80 (because of the previous filter).
5. Saw the packet count per IP – the biggest talker was 10.1.10.130, the rest had only a handful of packets.
6. Follow TCP Stream on a few selected IPs (e.g., 10.1.10.13, 10.1.10.27, 10.1.10.29, 10.1.10.15, 10.1.10.16). - the single SYN‑SYN/ACK‑ACK‑GET‑200‑FIN sequence.
7. Confirmed that each of those hosts performed exactly one HTTP request/response (tiny web page).
8. ARP filter (arp) to locate the scanner.arp → saw a flood of “Who has 10.1.10.x? Tell 10.1.10.33”. -Identified 10.1.10.33 as the probing host.
9. Answer the MCQ – the two IPs with identical minimal‑HTTP behaviour and equal packet counts are 10.1.10.13 and 10.1.10.29.
10. What I looked for:
    Port 80 traffic → tells us which hosts run a web service.
    Number of packets per host → distinguishes a busy HMI (many packets) from simple status pages (few packets).
    Exact TCP flow (SYN‑SYN/ACK‑ACK‑GET‑200‑FIN) → confirms a single‑request web endpoint.
    ARP probe → shows who is scanning the subnet (helps separate scanner from targets).

My Initial score when I first participated was 62.07/100.0 with Top 23rd position.
.
.
.
See attached image for scoreboard...
