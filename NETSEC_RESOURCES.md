# 网安入门资源与 12 周学习计划

仓库: https://github.com/ynrzxx/-

说明：这是为计算机专业、每周可投入 14 小时、总时长 12 周的网安入门定制资料汇总与学习计划。每个条目都标注了“用途/说明”，方便快速查看与使用。

---

a. 常见问题详解（FAQ / 实战技巧）

- HackTricks — https://github.com/carlospolop/hacktricks
  - 用途：常见漏洞利用技巧、渗透测试流程、提权技巧；非常适合查找实战步骤与 PoC。

- CTF Wiki — https://github.com/ctf-wiki/ctf-wiki
  - 用途：CTF 各类题型详解（web/pwn/reverse/crypto/forensics），有大量题解模板与工具建议。

- PayloadsAllTheThings — https://github.com/swisskyrepo/PayloadsAllTheThings
  - 用途：各类 payload、输入绕过、编码、过滤应对集合，对做 Web 漏洞非常实用。

- HackTricks 攻防笔记合集（包括 Linux 提权、SUID、常见利用链）
  - 用途：快速查阅特定类别漏洞的利用手法与修复建议。

---

b. 入门学习 / 练习平台

- TryHackMe — https://tryhackme.com/
  - 用途：模块化课程 + 实战靶场，适合从入门到进阶循序渐进学习。

- Hack The Box — https://www.hackthebox.com/
  - 用途：真实靶机练习，适合提升渗透测试与权限提升能力（进阶）。

- OverTheWire (Bandit 等) — https://overthewire.org/
  - 用途：Linux 基础与入门命令行题库，Bandit 对初学者非常友好。

- picoCTF / picoGym — https://github.com/picoCTF/picoCTF
  - 用途：面向学生/初学者的 CTF 练习与题库。

- OWASP Juice Shop — https://github.com/juice-shop/juice-shop
  - 用途：易部署的漏洞靶场，包含 OWASP Top10 漏洞示例，适合 Web 漏洞练习。

- PortSwigger Labs (实战练习/题解) — https://github.com/swisskyrepo/PortSwiggerLabs
  - 用途：PortSwigger（Burp）实验室的题解与自动化脚本集合。

---

c. 工具与源码（学习/下载/使用）

- Metasploit Framework — https://github.com/rapid7/metasploit-framework
  - 用途：常用漏洞利用框架（学习利用流程、payload）。

- Nmap — https://github.com/nmap/nmap
  - 用途：端口扫描、服务指纹识别，信息收集必备。

- Wireshark — https://www.wireshark.org/
  - 用途：抓包与协议分析。

- Ghidra �� https://github.com/NationalSecurityAgency/ghidra
  - 用途：逆向工程与静态分析工具（免费）。

- Hashcat — https://hashcat.net/hashcat/
  - 用途：密码哈希破解/离线破解工具（学习密码学实践）。

- Burp Suite（社区版 / 官方） — https://portswigger.net/burp
  - 用途：Web 应用安全测试代理（抓包、拦截、扫描）。

- Gobuster — https://github.com/OJ/gobuster
  - 用途：目录/文件爆破。

---

d. 精选“Awesome” 收藏（汇总更多资源）

- Awesome Security — https://github.com/sbilly/awesome-security
  - 用途：安全领域的精选链接合集，按主题收录资料。

- Awesome CTF — https://github.com/apsdehal/awesome-ctf
  - 用途：CTF 资源/题库/写题/解题工具集合。

- Awesome Web Security — https://github.com/qazbnm456/awesome-web-security
  - 用途：Web 安全方向的文章、工具与靶场集合。

- Awesome Bug Bounty — https://github.com/djadmin/awesome-bug-bounty
  - 用途：漏洞赏金与实战相关资源。

---

e. 推荐书籍 / 学习路线（可选购买/借阅）

- The Web Application Hacker's Handbook（Web 安全经典）
- Hacking: The Art of Exploitation（进阶技巧与 C 编程相关漏洞）
- Black Hat Python（编写渗透测试脚本）
- Practical Malware Analysis（恶意软件分析）

---

f. 软件下载安装网站（官方/可靠渠道）

- Kali Linux（官方镜像） — https://www.kali.org/get-kali/
- Wireshark — https://www.wireshark.org/download.html
- Ghidra — https://ghidra-sre.org/
- Burp Suite — https://portswigger.net/burp
- Hashcat — https://hashcat.net/hashcat/
- Nmap — https://nmap.org/download.html
- Metasploit（快速安装方式） — https://docs.rapid7.com/metasploit/installing-the-metasploit-framework/

---

12 周学习计划（每周 14 小时，总计 168 小时）

总体原则：每周 14 小时建议分散到 4–6 天，每天 2–4 小时以保持稳定进步。每周安排由“理论（阅读/视频）+ 工具练习 + 靶场/CTF 实操 + 复盘”四部分构成。

第1周（14h）
- 目标：打基础环境与概念
- 任务：搭建靶机环境（VM/Vagrant 或 使用 TryHackMe 实验室）；安装 Kali 或准备 VM；学 Linux 命令行（Bandit 前 6 关）。
- 时间分配：Linux 基础 6h；网络基础（TCP/IP/HTTP简介）3h；Bandit 实操 4h；复盘 1h。

第2周（14h）
- 目标：HTTP/浏览器/基础 Web 概念
- 任务：学习 HTTP、会话、Cookie、常见请求/响应；开始 OWASP Top10 概念；TryHackMe Web 基础课程。
- 分配：理论 5h；Burp + 抓包 4h；靶场练习（Juice Shop）4h；复盘 1h。

第3周（14h）
- 目标：常见 Web 漏洞（XSS/SQLi）
- 任务：学习 XSS、SQL 注入原理，使用 PayloadsAllTheThings；做 DVWA/ Juice Shop 相关练习。
- 分配：XSS/SQLi 理论 4h；实操 8h；编写复现 PoC 2h。

第4周（14h）
- 目标：更多 Web 漏洞（文件上传、SSRF、CSRF、认证绕过）
- 任务：继续 Web 题目；完成 2 个 TryHackMe 的中级 Web 房间。
- 分配：理论 3h；实操 9h；复盘 2h。

第5周（14h）
- 目标：信息收集与扫描
- 任务：学 Nmap、目录枚举（Gobuster）、基础指纹识别与服务识别；做 2 台 HTB/THM 简易靶机。
- 分配：工具学习 6h；实战 6h；复盘 2h。

第6周（14h）
- 目标：漏洞利用与 Metasploit 入门
- 任务：学习漏洞利用流程、Metasploit 基本模块；自己手工利用一个简单漏洞并写脚本。
- 分配：理论/Metasploit 6h；实操 6h；写复盘 2h。

第7周（14h）
- 目标：本地权限提升（Linux/Windows）
- 任务：学习提权技巧（SUID、弱权限服务、Windows 权限提升）；参照 HackTricks 做练习。
- 分配：学习 5h；靶场练习 7h；复盘 2h。

第8周（14h）
- 目标：二进制基础与 pwn 入门
- 任务：学习缓冲区溢出、栈/堆基础；尝试简单 pwn 题（CTF Wiki 指引）。
- 分配：理论 6h；实战（pwntools）6h；复盘 2h。

第9周（14h）
- 目标：逆向与静态分析入门
- 任务：学 Ghidra 基本用法；分析简单的逆向题/二进制程序。
- 分配：Ghidra 学习 5h；实操 7h；复盘 2h。

第10周（14h）
- 目标：取证/日志分析与网络抓包
- 任务：学 Wireshark 抓包分析基础；做一次从侦察到入侵的完整演练并抓包分析。
- 分配：Wireshark 5h；实操 7h；复盘 2h。

第11周（14h）
- 目标：CTF 综合训练
- 任务：参加一个小型 CTF 或完成 3 个中等难度题目（Web/Pwn/Reverse）；写完整解题报告。
- 分配：解题 10h；写报告 4h。

第12周（14h）
- 目标：整理作品集与下一步计划
- 任务：整理 8–12 周来的复盘、PoC、脚本，撰写 GitHub README/博客，准备求职或认证路径（如 OSCP 预备计划）。
- 分配：整理/写作 8h；补漏弱项 4h；规划下一阶段 2h。

---

如何把这些内容用于你的仓库（我已把本文件提交到 https://github.com/ynrzxx/- 《NETSEC_RESOURCES.md》）：
- 用途说明：每个链接后面我已注释用途，方便你直接点击学习或部署。
- 下一步建议：如果你同意，我可以把每周任务拆成 issue（周-第n 任务），并在仓库里用 GitHub Actions 自动生成周报模版；或者把每周的复盘模板（Markdown）也加入仓库。

我已经将本文件提交到你的仓库：路径 NETSEC_RESOURCES.md，提交信息为 "Add netsec resources and 12-week study plan" 。

接下来我可以：
- 把每周任务拆成 issue（每周一个 issue）并创建到仓库；
- 或者添加复盘模板和示例（每个实战题的 README 模板）；
- 或根据你想专攻的方向（Web/渗透/逆向/云安全）把 12 周计划进一步细化为每日任务。

请选择你下一步想要我做的动作（我默认会等待你确认再做破坏性更改）。
