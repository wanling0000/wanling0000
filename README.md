# Hi there 👋 I'm Wanling

💻 Software developer, Google Summer of Code 2025 & 2026 @ [JabRef](https://github.com/JabRef/jabref)  
🎓 MSc in Software Design & Development (First Class Honours) @ University of Galway  
📍 Galway, Ireland  
🔗 [LinkedIn](https://www.linkedin.com/in/wanling-fu/)

---

## 🚀 About Me

I work mostly in Java, on backend services, developer tooling and open source.

I like problems that take some digging: a binary that builds fine and then fails at runtime, or a merge that Git gets wrong. I read the source, find the cause, and leave a test and some documentation behind.

---

## 🌱 Open Source

**JabRef**, an open-source reference manager written in Java · [**36 merged pull requests**](https://github.com/JabRef/jabref/pulls?q=is%3Apr+is%3Amerged+author%3Awanling0000)

**GSoC 2026: GraalVM Native Image support** · [Report](https://github.com/wanling0000/gsoc-2026-report-jabref)
- Added native builds for all four JabRef applications: CLI, language server, HTTP server and JavaFX desktop app
- Native CLI starts in about 2.1 s, compared with 4.0–5.3 s on the JVM, and the download is 74% smaller than the jpackage version ([benchmark](https://github.com/wanling0000/jabkit-startup-benchmark))
- Built smoke tests that run the real CLI and server binaries in GitHub Actions
- Traced a native-image crash to Apache PDFBox and suggested the fix, which was adopted upstream ([PDFBOX-6214](https://issues.apache.org/jira/browse/PDFBOX-6214), [PDFBOX-6219](https://issues.apache.org/jira/browse/PDFBOX-6219))

**GSoC 2025: Git support** · [Report](https://github.com/wanling0000/gsoc-2025-report-jabref) · [Blog post](https://github.com/JabRef/blog.jabref.org/pull/126)
- Users can share, commit, pull and push their BibTeX libraries from inside JabRef
- Designed a semantic three-way merge that compares entries field by field and asks the user only about real conflicts

---

## 💼 Experience

**Web Development Intern @ Babylon**
- Built Connections and Chat features with TypeScript, React, Next.js and Firebase
- Wrote Firebase Security Rules to control data access for users and groups

**Teaching Assistant @ University of Galway**
- Supported about 100 students across two software engineering modules
- Helped debug 50+ Java issues and gave written feedback on code

---

## 🧠 Projects

**🌡️ MSc Project: Thermal Comfort App** · [Backend](https://github.com/wanling0000/thermal-comfort-app) · [Mobile](https://github.com/wanling0000/thermal-comfort-mobile-app)
- Collects Bluetooth temperature readings and user feedback, then gives personalised comfort insights
- Spring Boot and PostgreSQL backend with JWT authentication; React Native app with a native Swift Bluetooth module

**🛠 JabRef Native Image tooling** · [Environment setup](https://github.com/wanling0000/jabref-native-env) · [Experiments](https://github.com/wanling0000/jabref-native-lab)
- One-command setup of a Linux machine for building JabRef native images
- Small, isolated experiments that test how libraries such as Lucene, PDFBox and JGit behave in a native image

---

## 🧰 Tech Stack

**Languages**  
`Java` `Python` `TypeScript` `JavaScript` `SQL`

**Backend & Data**  
`Spring Boot` `REST APIs` `PostgreSQL` `MySQL` `Redis` `Firebase`

**Frontend & Mobile**  
`React` `Next.js` `React Native`

**Build, Test & Cloud**  
`GraalVM Native Image` `Gradle` `JUnit` `Mockito` `GitHub Actions` `Docker` `AWS EC2`

---

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://streak-stats.demolab.com?user=wanling0000&theme=github-dark-blue&hide_border=true&hide_current_streak=true&disable_animations=true">
    <img alt="GitHub contribution streak" src="https://streak-stats.demolab.com?user=wanling0000&theme=default&hide_border=true&hide_current_streak=true&disable_animations=true">
  </picture>
</p>
