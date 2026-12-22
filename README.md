# Hunting the Hidden: A SOC Analyst’s Guide to Linux Threat Detection 2

Hey, fellow digital detectives and blue teamers! 👋

In the high-stakes game of cybersecurity, attackers are always trying to blend in. They gain initial access to a Linux system, and their first priority is often to understand their new environment — this is the Discovery phase. But how do we, as defenders, spot these sneaky activities when attackers use the very same commands we do?

Today, we’re diving into the “Linux Threat Detection 2” room on TryHackMe. This room is a fantastic, hands-on lab that simulates real-world scenarios where we, as SOC analysts, must uncover the footprints of an intruder. We’ll learn how to differentiate between legitimate and malicious commands, hunt for advanced attacker TTPs (Tactics, Techniques, and Procedures), and trace their actions across a Linux system. Let’s sharpen our detection skills!

<img width="1842" height="385" alt="image" src="https://github.com/user-attachments/assets/737651eb-d108-4bf4-8b8c-78418793e880" />

## Part 1: The Attacker’s First Steps (Discovery Overview)

Imagine landing in an unfamiliar Linux server with just a command-line. What’s your first move? You’d probably run pwd, ls, whoami, right? Attackers do the same! They use common commands to gather information about the OS, filesystem, users, groups, processes, and network.

The trick for us is to recognize when these innocent-looking commands are being used with malicious intent. For example, the whoami command is a huge red flag if run by a web server process, as legitimate applications rarely need to know their own user ID in that context.

### Room Questions (Task 2) 📌

**Run systemd-detect-virt to detect the system's cloud. What is the command's output you discovered?**

**Answer:** Amazon

**How we found it 🕵️‍♀️:** We simply executed the systemd-detect-virt command in the terminal. Its output directly revealed the cloud environment.

<img width="1012" height="205" alt="image" src="https://github.com/user-attachments/assets/0eb90a95-f77a-431f-a5ae-8f2268c32253" />

**Now run ps aux and look for EDR or antivirus processes. What is the full path to the detected antimalware binary?**

**Answer:** /var/lib/ultrasec/malscan

**How we found it 🕵️‍♀️:** We ran ps aux to list all running processes. Then, we used grep with common EDR/antivirus keywords (like "EDR", "antivirus", "malware", "secure") to find the process. The output showed /var/lib/ultrasec/malscan as a running antimalware binary.

<img width="1918" height="527" alt="image" src="https://github.com/user-attachments/assets/0504766d-52a5-4cda-9a9f-0b6f77669aca" />

## Part 2: Advanced Reconnaissance (Detecting Discovery)

After initial basic discovery, attackers get more specific. Data stealers hunt for secrets, cryptominers check CPU/GPU, and botnets scan for new victims.

Detecting these specialized discovery commands usually involves auditd or other runtime monitoring tools. The real challenge is context: who ran the command, and why? A whoami from a web server is suspicious, but a ping from a network monitoring tool might be legitimate. We use process tree analysis to understand the "who" and "why."

In this task, we investigate a scenario where the itsupport user launches the hostname command, triggering an alert. We need to follow the trail.

### Room Questions (Task 3) 📌

**What is the path of the script that initiated the “hostname” command?**

**Answer:** /home/itsupport/debug.sh

**How we found it 🕵️‍♀️:** The room guides us to use ausearch -i -x hostname to find the hostname command's execution. In the audit logs, we then look at the parent process (ppid) to trace it back. This reveals a script being executed, likely /home/itsupport/debug.sh.

<img width="1918" height="852" alt="image" src="https://github.com/user-attachments/assets/c5668fca-a719-492e-a962-8754a526eb69" />

<img width="1337" height="350" alt="image" src="https://github.com/user-attachments/assets/86404afa-1d39-4ee0-a11d-6e33656e5ac9" />

**What was the last Discovery command launched by the script?**

**Answer:** ps -eo pid,ppid,cmd,%mem,%cpu — sort=-%cpu

**How we found it 🕵️‍♀️:** After identifying debug.sh, we can either cat /home/itsupport/debug.sh to view its contents directly or use ausearch -i --ppid <PID of debug.sh> to find all child processes it launched. The script's content or the audit logs clearly show this ps command as the last discovery command.

<img width="1918" height="190" alt="image" src="https://github.com/user-attachments/assets/49a9a724-c5e2-404a-901c-fa8003041be4" />

**Looking at the script content, what’s the email of the script author?**

**Answer:** greg@tryhackme.thm

**How we found it 🕵️‍♀️:** By using cat /home/itsupport/debug.sh, we examine the script's contents. The author's email is typically found in comments or metadata within the script itself.

<img width="1206" height="700" alt="image" src="https://github.com/user-attachments/assets/baf8703b-b862-4559-b32c-863027b15eec" />

## Part 3: Why They Attack (Motivation & Ingress Tool Transfer)

Attackers have diverse motivations: some aim for quick gains (“Hack and Forget”), like installing cryptominers or enrolling systems into botnets. To achieve this, they need to transfer their tools onto the victim machine, a phase called Ingress Tool Transfer.

Join at 30% off

Common commands used for ingress are wget, curl, and scp. We can detect these by monitoring auditd logs for command executions or by looking for new SSH logins when scp is initiated from the attacker's machine.

### Room Questions (Task 4) 📌

**From which domain was the Elastic agent downloaded?**

**Answer:** artifacts.elastic.co

**How we found it 🕵️‍♀️:** We searched ausearch -i -x wget or ausearch -i -x curl for downloads. The audit logs clearly show a wget command downloading from artifacts.elastic.co.

<img width="1236" height="315" alt="image" src="https://github.com/user-attachments/assets/e9628d67-1853-4ab2-a25e-34cbfd8cd8e2" />


**What is the full path to the downloaded “helper.sh” script?**

**Answer:** /var/tmp/helper.sh

**How we found it 🕵️‍♀️:** Similar to the previous question, ausearch logs for wget or curl commands will show the full path specified by the -O flag in the command line (e.g., wget ... -O /var/tmp/helper.sh).

<img width="1241" height="286" alt="image" src="https://github.com/user-attachments/assets/4137a11f-f7af-41ee-ae33-75f052885741" />


**Which of the downloaded files is more likely to be malicious: The one downloaded with curl or wget?**

**Answer:** curl

**How we found it 🕵️‍♀️:** The room’s scenario often implies certain tools are used by attackers for specific purposes. curl in this context might be used for a more stealthy or custom download, or the associated URL is identified as malicious via threat intel. The context in the room hints that the curl download is the more likely malicious one, as wget might download legitimate software (like an Elastic agent).

## Part 4: Case Study — The Dota3 Cryptominer ⛏️

Now, let’s apply our knowledge to a real-world example: the Dota3 cryptominer. This malware shows how common TTPs combine to create a full infection chain.

### Initial Access & Discovery (Task 5)

The Dota3 botnet uses SSH brute-forcing to gain initial access, often targeting the root user with weak passwords. Once in, it runs discovery commands to gather system info (CPU, RAM)—a clear indicator of a cryptominer. It also searches for EDR processes with egrep to avoid detection.

### Persistence & Miner Setup (Task 6)

Dota3 achieves persistence by changing user passwords, replacing SSH keys, and installing its own binaries. It uploads a malicious archive (e.g., kernupd.tar.gz) via SCP, unpacks it into a hidden /tmp/.X26-unix/.rsync/c folder, and then launches two binaries with nohup: tsm (a custom network scanner) and initall (the XMRig cryptominer). The tsm scanner is configured to scan internal networks like 10.10.12.1-10.10.12.10 for other vulnerable SSH systems.

### Room Questions (Task 5) 📌

**Which IP address managed to brute-force the exposed SSH?**

**Answer:** 45.9.148.125

**How we found it 🕵️‍♀️:** By analyzing auth.log for "Accepted password" entries, specifically filtering logs from /home/ubuntu/scenario/audit.log with ausearch -i -if /home/ubuntu/scenario/audit.log, we look for successful logins from external IPs.

<img width="1251" height="347" alt="image" src="https://github.com/user-attachments/assets/ffeddecc-54a7-4ac1-9091-8bfd1db1ee90" />


**Which command did the attacker use to list the last logged-in users?**

**Answer:** last

**How we found it 🕵️‍♀️:** Within the auditd logs (ausearch -i -if /home/ubuntu/scenario/audit.log), we search for discovery commands. The last command would be logged as part of the attacker's reconnaissance.

<img width="1250" height="117" alt="image" src="https://github.com/user-attachments/assets/d32270d7-b8a7-4c04-9165-2f5c608ee0d5" />


**Which three EDR processes did the attacker look for with “egrep”?**

**Answer:** ds_agent,falcon,sentinel

**How we found it 🕵️‍♀️:** We search ausearch -i -if /home/ubuntu/scenario/audit.log for egrep commands. Attackers use egrep to check for running EDR/antivirus processes to see if they are being monitored. The egrep command line will contain these names.

<img width="1242" height="220" alt="image" src="https://github.com/user-attachments/assets/59c4d257-1fc5-4e03-ae29-0614d7c0f76d" />


### Room Questions (Task 6) 📌

**What is the name of the malicious archive that was transferred via SCP?**

**Answer:** kernupd.tar.gz

**How we found it 🕵️‍♀️:** We review auditd logs (ausearch -i -if /home/ubuntu/scenario/audit.log) for scp commands. The log entry for the file transfer will reveal the archive name.

<img width="1218" height="210" alt="image" src="https://github.com/user-attachments/assets/2758b560-8d03-406b-b66e-a3b3c18bc4a4" />


**What was the full command line of the cryptominer launch?**

**Answer:** nohup /tmp/.apt/kernupd/kernupd

**How we found it 🕵️‍♀️:** We look for nohup commands in the auditd logs. The output will show the full command line, including the path to the cryptominer binary.

<img width="352" height="247" alt="image" src="https://github.com/user-attachments/assets/3b575bfb-138d-4a90-82fd-1a0adbe24fdf" />


**Which IP address range did the attacker scan for an exposed SSH?**

**Answer:** 10.10.12.1–10.10.12.10

**How we found it 🕵️‍♀️:** The auditd logs for the tsm scanner (nohup /tmp/.X26-unix/.rsync/c/tsm ...) will show the arguments passed to it, including the IP range it was configured to scan.

<img width="1197" height="127" alt="image" src="https://github.com/user-attachments/assets/6c9e9381-0e78-4857-bd8b-75fdc76fb229" />

## Conclusion ✨

This room was a fantastic deep dive into “Hack and Forget” attacks on Linux. We’ve traced the entire kill chain, from initial SSH brute-forcing and discovery commands to malware transfer, cryptominer setup, and persistence. The key takeaway is the power of auditd and authentication logs, combined with process tree analysis, to detect these automated threats.

By learning to spot these TTPs, you’re not just identifying an attack; you’re understanding the attacker’s playbook.

## ☕ A Note from Me

Hi, I’m Furkan. In this post, I tried to guide you through a comprehensive investigation into detecting “Hack and Forget” attacks and cryptominers on Linux, emphasizing how to use various log sources and tools to uncover attacker TTPs. I hope our collaborative investigation was a helpful walkthrough of a real-world scenario.

If you’d like to read more content about cybersecurity, tutorials, or technical reflections, feel free to follow me on Medium:

📚 More articles here: medium.com/@furkanctiner

If this content brought you value and you’d like to support me, you can buy me a coffee:

➡️ buymeacoffee.com/furkanctinn

Thanks for reading! 🙏

## Original Source and Attribution

Original Author: Furkanctiner

Original Documentation: https://medium.com/@furkanctiner/hunting-the-hidden-a-soc-analysts-guide-to-linux-threat-detection-2-%EF%B8%8F-%EF%B8%8F-4cf2c549f235

## Attribution

A huge credit to Furkanctiner for creating the original documentation featured in this repository!

I have completed this learning path myself and am sharing these materials here as evidence of my course completion and to track my personal learning journey.

Thanks for reading.
