---
id: inbox_a59b61c8
date: 2026-12-14
source_ref: "[[00-inbox/2026-12-14/0330-cloudflare-blog-programmable-flow-protection-is-now-gene-75d8]]"
title: "Programmable Flow Protection is now generally available"
url: https://blog.cloudflare.com/programmable-flow-protection-ga/
source: cloudflare-blog
published_at: 2026-12-14T14:00:00+00:00
fetched_at: 2027-01-02T03:32:35.720270+00:00
model: claude-sonnet-5-5
tokens_in: 0
tokens_out: 0
summary_zh: "讓客戶自己寫一段 C 程式，在 Cloudflare 邊緣逐封包決定自訂 UDP 協定的流量放行或丟棄。 **Why** 通用 DDoS 防護看不懂遊戲、串流等自訂協定，隨機 payload 的 UDP 洪水看起來很像正常流量，只能用連接埠限流，容易誤傷真實玩家。 **How** 程式實作 cf_ebpf_main 回傳 PASS 或 DROP，上傳時以固定旗標的 clang 編譯成 eBPF，再由基於 PREVAIL 的 pfp-verifier 用抽象解譯證明記憶體存取安全、迴圈會終止、每條路徑都有判定；程式在使用者空間執行，無法執行時採 fail open 放行。 **What** Programmable Flow Protection 對 Magic Transit 客戶正式 GA。開源 pfp-tools（Apache 2.0，含 headers、verifier 與五個範例程式），程式上限 10,000 條 eBPF 指令；官方數據顯示 96% 的執行在 32 微秒內完成、99% 在 64 微秒內。另新增儀表板、Network Analytics 分析、參數 map、BLAKE2b，以及 PCAP debug endpoint 可拿封包檔離線測試判定結果。"
key_points:
  - "以 pfp-verifier（cargo install）加上文件指定的 clang 旗標，可在上傳前本機驗證；程式上限 10,000 條 eBPF 指令，文中範例皆少於 200 條"
  - "2026 年 12 月 1 日前一週的量測：96% 執行低於 32 微秒、99% 低於 64 微秒"
  - "範例用協定結構判別洪水：QUIC 檢查 fixed bit 0x40 並丟棄小於 1,200 bytes 的 Initial 封包；媒體流量依 RFC 9443 用首位元組區分協定；另有 challenge-response 對抗偽造來源 IP"
tags: [ddos, ebpf, magic-transit, udp, cloudflare]
topics: [security, engineering.architecture]
importance: 3
novelty: 4
insight_quality: 3
insight_type: tool
deep_dive_candidate: false
deep_dive_approved: false
---

## Programmable Flow Protection is now generally available

讓客戶自己寫一段 C 程式，在 Cloudflare 邊緣逐封包決定自訂 UDP 協定的流量放行或丟棄。

**Why** 通用 DDoS 防護看不懂遊戲、串流等自訂協定，隨機 payload 的 UDP 洪水看起來很像正常流量，只能用連接埠限流，容易誤傷真實玩家。

**How** 程式實作 cf_ebpf_main 回傳 PASS 或 DROP，上傳時以固定旗標的 clang 編譯成 eBPF，再由基於 PREVAIL 的 pfp-verifier 用抽象解譯證明記憶體存取安全、迴圈會終止、每條路徑都有判定；程式在使用者空間執行，無法執行時採 fail open 放行。

**What** Programmable Flow Protection 對 Magic Transit 客戶正式 GA。開源 pfp-tools（Apache 2.0，含 headers、verifier 與五個範例程式），程式上限 10,000 條 eBPF 指令；官方數據顯示 96% 的執行在 32 微秒內完成、99% 在 64 微秒內。另新增儀表板、Network Analytics 分析、參數 map、BLAKE2b，以及 PCAP debug endpoint 可拿封包檔離線測試判定結果。

### 重點
- 以 pfp-verifier（cargo install）加上文件指定的 clang 旗標，可在上傳前本機驗證；程式上限 10,000 條 eBPF 指令，文中範例皆少於 200 條
- 2026 年 12 月 1 日前一週的量測：96% 執行低於 32 微秒、99% 低於 64 微秒
- 範例用協定結構判別洪水：QUIC 檢查 fixed bit 0x40 並丟棄小於 1,200 bytes 的 Initial 封包；媒體流量依 RFC 9443 用首位元組區分協定；另有 challenge-response 對抗偽造來源 IP

**原文：** [cloudflare-blog](https://blog.cloudflare.com/programmable-flow-protection-ga/)

---

### 📄 原文內容

<details>
<summary>點此展開 / 收合</summary>

Generic DDoS protection works well for protocols it understands. Think about HTTP traffic: DDoS protection can access the full context of the application, such as headers and body, and fingerprint a surge in spurious traffic and block it. But when an application uses a custom protocol, for example for a gaming application or media stream, DDoS protection has limited context on what legitimate requests look like. It can still rely on network-layer signals such as packet rates, source reputation, and anomalies in the IP and UDP headers, but a UDP flood of random payloads can look a lot like real traffic. The safe fallback, a rate limit on the port, can't tell players from bots and will likely impact legitimate traffic. Meanwhile, the people who built the protocol know what a valid packet looks like and they could create the custom logic that separates valid from malicious traffic. Today, Programmable Flow Protection (PFP) is generally available (GA) for Magic Transit customers. With PFP, you turn that knowledge into a C program that decides, packet by packet, whether UDP traffic to your network passes or drops. The program is deployed straight onto the Cloudflare global network and it runs at the edge so your application only sees the clean traffic. We introduced Programmable Flow Protection in beta earlier this year, and it's already in production protecting traffic for gaming applications. It's the first DDoS mitigation service that runs code written by its customers, for their own protocols, on Cloudflare’s network. Running your own code on live traffic only works if you can check that code first, so that's where most of our work since the beta has gone. In this post, we'll cover what changed, how to verify a program on your own machine and test it against real traffic, and how to deploy it. Along the way, we'll show short programs for game, media, QUIC, and VPN protocols. All Magic Transit customers can add PFP to their contract — contact your account team to get started. A quick refresher A program deployed on PFP is a C function, cf_ebpf_main , that receives each ingress UDP packet to your protected prefixes, starting at the IP header, and returns CF_EBPF_PASS or CF_EBPF_DROP . Cloudflare compiles it to eBPF and runs it in user space on the server that receives the packet, after our existing DDoS mitigations. Helper functions let the program keep state per source IP or per flow, send a challenge back to the client, compute hashes and keyed hashes, and tag packets for Network Analytics. On each server, a packet goes through four steps. The allowlisted sources pass. If the packet doesn't match the expression of the rule for that data center, it passes. If the program has blocklisted the source IP, the packet drops without running the program. Otherwise the program runs and its verdict applies. If a program can't run for any reason, the packet passes. Programmable Flow Protection fails open, so a program that can't run doesn't block your traffic. What's new since the beta An open-source verifier and headers. cloudflare/pfp-tools contains the C headers every program includes and pfp-verifier , the verifier that checks every upload. Both are Apache 2.0 licensed and published on crates.io . Example programs. Five complete programs in pfp-tools , with a Makefile that compiles each one with our upload flags and runs pfp-verifier on it. The example pages in the docs walk through each of them. Dashboard and analytics. The dashboard now covers the full workflow: upload programs, create rules, and review verdicts by program, rule, and custom tag in Network Analytics. New helpers. Parameter maps let programs read per-IP values that you update through the API. BLAKE2b is now available for hashes and keyed hashes, alongside SHA-256 and SHA-512. New documentation and an agent skill. The docs are now organized by task, from a first program to a staged rollout, and a new skill helps coding agents write and deploy programs. Checking a program before you upload it When you upload a program, we compile it in a sandbox with clang and a fixed set of flags, and then run pfp-verifier on the result. The verifier is built on PREVAIL , an open-source eBPF verifier based on abstract interpretation. Instead of running the program on sample packets, it follows every path through the program. At each instruction, it tracks what each register could hold, such as a range of numbers or a pointer at a known offset into the packet. It accepts the program only if it can prove three things for every possible input: every memory access stays inside memory the program is allowed to touch, every loop terminates, and every path returns a known verdict. For this reason, the QUIC snippet shown below validates its pointer against headers.data_end prior to parsing header fields. Omitting this check causes the verifier to block the upload, resulting in Upper bound must be at most packet_size . We pair static verification with strict runtime isolation to protect shared edge infrastructure. User-defined code executes solely in user space, never in the kernel, and it interacts only with approved helper functions, allowing custom code to run safely across shared infrastructure. Our API runs the pfp-verifier release published on crates.io. With the clang version listed in the docs and the same flags, you can run exactly the same check before you upload anything. Here it checks the QUIC program from later in this post: git clone https://github.com/cloudflare/pfp-tools.git
cargo install --locked pfp-verifier

clang -O2 -target bpf -mllvm -bpf-stack-size=8192 \
 -Wall -Werror -fno-gnu-inline-asm -Wformat=2 -Wconversion \
 -Wimplicit-fallthrough -Werror=format-security -nostdlibinc \
 -D__x86_64__ -D__LP64__ \
 -I pfp-tools/pfp-headers/include \
 -c quic_initial.c -o quic_initial.o

pfp-verifier quic_initial.o
67 The output is the number of eBPF instructions in the program. A program can have up to 10,000, and every program in this post uses fewer than 200. The examples directory has a Makefile that compiles and verifies all of its programs in one step. To check your own program the same way, copy it into the directory and run make : $ make -s -C pfp-tools/examples
build/challenge_response.o: verified, 165 instructions, 2288 bytes
build/flow_handshake.o: verified, 69 instructions, 1328 bytes
build/header_validation.o: verified, 75 instructions, 1264 bytes
build/parameter_map_policy.o: verified, 82 instructions, 1368 bytes
build/rate_limit.o: verified, 36 instructions, 912 bytes For real-time applications like online gaming or voice communications, latency impact per packet is a crucial factor. Across our global network, we continuously measure execution duration for every invocation. Data collected over the week leading up to December 1, 2026, demonstrates that 96% of executions finished in under 32 microseconds, with 99% completing within 64 microseconds. To put this performance into perspective, since light travels approximately 6 km through optical fiber in 32 microseconds, running your custom filtering logic directly at our edge adds less delay than adding a tiny stretch of physical fiber to your path. Testing what a program decides While verification guarantees that a program is safe, checking whether it correctly admits legitimate users and filters out malicious traffic requires testing against actual packet data. This is where the built-in PCAP debug endpoint can help. The PCAP debug endpoint runs an uploaded program against a packet capture and returns the same capture with the verdict and any tag as a comment on each packet. When the program sends a challenge, the challenge appears in the capture right after the packet that triggered it. Send a capture of legitimate traffic and one of attack traffic, up to 5 MB each, and check both in Wireshark: curl "https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/magic/programmable_flow_protection/configs/programs/$PROGRAM_ID/pcap" \
 --header "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
 --header "Content-Type: application/vnd.tcpdump.pcap" \
 --data-binary "@capture.pcap" \
 --output annotated.pcapng When both captures look right, a rule in monitoring mode shows what the program would do on live traffic, without dropping anything. The next sections cover programs for common protocols, and then how rules deploy them. Sample programs for common protocols Most UDP applications operate according to predictable patterns clients have to follow, such as fixed magic bytes, specific protocol versions, defined packet lengths, or initial handshake sequences. Malicious floods typically fail these structural requirements. The snippets detailed below provide examples for core use cases across online gaming, real-time audio, video streaming, and encrypted tunnels. Every program builds cleanly using our standard flags and successfully satisfies pfp-verifier . Game servers Game protocols are usually proprietary, so generic mitigation has nothing to check them against. The header validation example checks a game header field by field: magic value, version, message type, and declared length. It tags each kind of drop with its own value, so Network Analytics shows why packets were dropped. For floods from spoofed source IPs , the challenge-response example drops the first packet from an unknown source and has Cloudflare send back a random nonce. A real client echoes it and is verified for an hour. But a spoofed source never receives the nonce, so it never gets through. The flow handshake and rate limiting examples cover protocols that open with a connect message, and clients that send too much. Voice, video, and conferencing WebRTC and many conferencing platforms carry STUN, DTLS, TURN, and RTP on the same UDP port. RFC 9443 tells them apart by the first byte of the payload, and anything outside those ranges isn't media traffic: /* RFC 9443: the first byte tells the protocols on a shared port apart.
 * If you also multiplex QUIC on this port, accept 80-127 and 192-255. */
static inline int is_media_protocol(uint8_t b)
{
 return b = 20 && b = 64 && b = 128 && b The full program compiles to 58 instructions, and each branch can check more from there. Every STUN message carries the fixed magic cookie 0x2112A442 in bytes 4 to 7. For RTP, a program can add per-source rate limits, or require a STUN exchange before it passes media from a new source. Live streaming and other QUIC services QUIC has two rules that make many floods easy to recognize. Every QUIC version 1 packet sets the fixed bit ( 0x40 ) in its first byte. And RFC 9000 requires clients to pad every datagram that carries an Initial packet to at least 1,200 bytes, and requires servers to discard smaller ones. Discarding them on our network means they never cross your links or reach your QUIC stack: #define QUIC_PORT 443
#define QUIC_V1 0x00000001
#define QUIC_MIN_INITIAL 1200 /* RFC 9000, section 14.1 */

#define TAG_NOT_QUIC 1
#define TAG_SHORT_INITIAL 2

struct quic_long_hdr {
 uint8_t flags;
 uint32_t version;
} __attribute__((packed));

uint64_t cf_ebpf_main(void *state)
{
 struct cf_ebpf_generic_ctx *ctx = state;
 struct cf_ebpf_parsed_headers headers;
 struct cf_ebpf_packet_data *p;

 if (parse_packet_data(ctx, &p, &headers) != 0) {
 return CF_EBPF_DROP;
 }
 if (ntohs(headers.udp->dest) != QUIC_PORT) {
 return CF_EBPF_PASS;
 }

 struct quic_long_hdr *q = (struct quic_long_hdr *)(headers.udp + 1);
 if ((uint8_t *)(q + 1) > headers.data_end) {
 set_network_analytics_tag(TAG_NOT_QUIC);
 return CF_EBPF_DROP;
 }

 /* Every QUIC v1 packet sets the fixed bit (0x40), unless your
 * server advertises grease_quic_bit (RFC 9287). */
 if (!(q->flags & 0x40)) {
 set_network_analytics_tag(TAG_NOT_QUIC);
 return CF_EBPF_DROP;
 }

 /* Long header (0x80), packet type Initial (0x00), version 1:
 * clients must pad these datagrams to at least 1,200 bytes. */
 if ((q->flags & 0xB0) == 0x80 && ntohl(q->version) == QUIC_V1) {
 size_t payload_le

[... truncated for safety ...]

</details>