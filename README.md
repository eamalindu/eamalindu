<div align="center">

<img src="./header.svg" width="100%" alt="Hey, I'm Malindu. Backend Engineer, IT Professional, Applied AI Builder" />

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=22&pause=1000&color=0E75B6&center=true&vCenter=true&width=600&lines=Backend+Engineer+from+Sri+Lanka;I+teach+chatbots+some+manners;Java%2C+Spring+Boot+and+PHP;I+build+things+people+actually+use" alt="Typing intro" />

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/eamalindu)
[![GitHub followers](https://img.shields.io/github/followers/eamalindu?style=for-the-badge&logo=github&logoColor=white&color=181717)](https://github.com/eamalindu)
[![Profile Views](https://komarev.com/ghpvc/?username=eamalindu&style=for-the-badge&color=0e75b6)](https://github.com/eamalindu)

</div>

---

## 🧑‍💻 `whoami`

```java
public class Malindu {
    String role     = "Assistant Manager IT @ Metropolitan College";
    String location = "Sri Lanka 🇱🇰";
    String[] loves  = {"Enterprise systems", "Security", "Applied AI"};
    String studio   = "Pixelbros: Pixels to Production";

    String aiPhilosophy() {
        return "Rules for what I know, LLMs for what I don't.";
    }
}
```

I build the systems a college actually runs on, from registrations and attendance to an AI-powered WhatsApp chatbot. I don't bolt AI on as decoration. I pair it with business logic so it stays **reliable** and **doesn't burn money**.

---

## ⚡ Quick Facts

- 🥇 Gold medallist in Software Engineering, and in chess.
- 🎓 BIT (UCSC) and PGD in AI. Former lecturer at ESOFT Metro Campus.
- 🎡 Also the guy who builds the lucky draw wheels and Secret Santa spinners.

---

## 💼 What I Do

| | Area | What that means |
|:---:|---|---|
| 🏛️ | **Enterprise Systems** | Registration, attendance, payroll, inquiries and HR in Spring Boot and PHP |
| 🤖 | **Applied AI** | Hybrid rule/LLM bots: WhatsApp + Gemini (Metropolitan), web assistant (ESOFT) |
| 🔐 | **Security** | TOTP 2FA, RBAC, prepared statements, audit logs, security headers |
| 🔗 | **Integration** | IMS ↔ RMS sync, two systems that agree with each other (a rare sight) |

---

## 🛠️ Toolbox

<div align="center">

<img src="https://skillicons.dev/icons?i=java,spring,php,js,nodejs,express,html,css,bootstrap,jquery,mysql,cs,idea,git,cloudflare&perline=8" alt="Java, Spring, PHP, JavaScript, Node.js, Express, HTML, CSS, Bootstrap, jQuery, MySQL, C#, IntelliJ, Git, Cloudflare" />

</div>

---

## 🔓 Behind the College Walls

Internal systems I've built for Metropolitan College. The code stays private, but you can peek. **Click to open.**

<details>
<summary><b>👥 HRMS / Staff Portal</b>: the people side</summary>
<br>

A solo-built HR platform covering attendance, leave, payroll, IT tickets and announcements.

<code>Java</code> <code>Spring Boot</code> <code>Thymeleaf</code> <code>MySQL</code>
</details>

<details>
<summary><b>📦 Asset & Stationery Management</b>: nothing leaves unnoticed</summary>
<br>

Tracks assets and stationery stock, with printable QR labels and phone scanning.

<code>PHP</code> <code>MySQL</code> <code>Bootstrap</code>
</details>

<details>
<summary><b>🗄️ Vault</b>: the IT team's control room</summary>
<br>

Keeps an eye on system status and renewals, and holds the team's training courses.

<code>PHP</code> <code>MySQL</code>
</details>

<details>
<summary><b>🎓 Graduation Management System</b>: caps, gowns and a spin wheel</summary>
<br>

Runs the registration desk on graduation day, with a touchscreen lucky draw for students.

<code>PHP</code>
</details>

---

## 🤖 How My Chatbot Thinks

```mermaid
flowchart LR
    A[💬 Message] --> B{Known question?}
    B -- Yes --> C[⚡ Instant predefined reply]
    B -- No --> D[🧠 Gemini]
    C --> E[📲 WhatsApp]
    D --> E
```

---

## 🏆 Trophy Cabinet

<table>
  <tr>
    <td valign="top" width="50%">
      <h3>📋 Inquiry Management System</h3>
      <i>No inquiry left behind.</i><br><br>
      Inquiries, automated follow-ups and performance reports for a higher education institute, synced live with RMS.<br><br>
      <code>Spring Boot</code> <code>MySQL</code> <code>jQuery</code> <code>Spring Security</code><br><br>
      <a href="https://github.com/eamalindu/ims">View repo →</a>
    </td>
    <td valign="top" width="50%">
      <h3>🎓 Registration Management System</h3>
      <i>From "I'm interested" to enrolled.</i><br><br>
      Registration, batches, installments, attendance and academic performance for STEAM Higher Education Institute.<br><br>
      <code>Spring Boot</code> <code>JPA</code> <code>MySQL</code> <code>Excel reports</code><br><br>
      <a href="https://github.com/eamalindu/rms">View repo →</a>
    </td>
  </tr>
  <tr>
    <td valign="top" width="50%">
      <h3>🕐 EMC Attendance System</h3>
      <i>"I was there, I promise" now has receipts.</i><br><br>
      Production staff and student attendance for EMC Nittambuwa, with IP audit logging and email alerts.<br><br>
      <code>PHP</code> <code>MySQL</code> <code>Bootstrap</code> <code>PHPMailer</code><br><br>
      <a href="https://github.com/eamalindu/EMC-Attendance-System">View repo →</a>
    </td>
    <td valign="top" width="50%">
      <h3>🔐 Lecturer Search Tool</h3>
      <i>Find the lecturer. Lock out everyone else.</i><br><br>
      Staff management with TOTP 2FA, three-tier RBAC, PDF handling and a REST API.<br><br>
      <code>PHP</code> <code>MySQL</code> <code>Google Authenticator</code><br><br>
      <a href="https://github.com/eamalindu/Lecturer_Search_Tool/">View repo →</a>
    </td>
  </tr>
  <tr>
    <td valign="top" colspan="2">
      <h3>🤖 WhatsApp AI Chatbot</h3>
      <i>Replies faster than I do.</i><br><br>
      Production chatbot for Metropolitan College. Known questions get instant predefined answers, and the rest go to Gemini 2.5 Flash. Includes webhook verification and stale message filtering.<br><br>
      <code>Node.js</code> <code>Express</code> <code>Gemini</code> <code>WhatsApp Business API</code><br><br>
      <a href="https://github.com/eamalindu/whatsapp-claude-bot">View repo →</a>
    </td>
  </tr>
</table>

---

## 📊 Scoreboard

<div align="center">
  <img src="https://github-readme-stats.shion.dev/api?username=eamalindu&theme=tokyonight&hide_border=true&include_all_commits=true&count_private=true&show_icons=true" height="165" alt="GitHub stats" />
  <img src="https://github-readme-stats.shion.dev/api/top-langs/?username=eamalindu&theme=tokyonight&hide_border=true&layout=compact" height="165" alt="Top languages" />
  <br>
  <img src="https://github-readme-streak-stats.herokuapp.com/?user=eamalindu&theme=tokyonight&hide_border=true" height="165" alt="GitHub streak" />
</div>

---

<div align="center">

### 🐍 My contributions, getting eaten

<img src="https://raw.githubusercontent.com/eamalindu/eamalindu/output/snake.svg" alt="Snake animation" />

**Got a system that needs building? [Let's talk](https://www.linkedin.com/in/eamalindu)** 🚀

<img src="./footer.svg" width="100%" alt="Thanks for stopping by!" />

</div>
