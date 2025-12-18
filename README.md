# cs305-portfolio
Portfolio of projects from CS 305


Artifact Included
For my portfolio artifact, I included my Artemis Financial Practices for Secure Software Report from Project Two. This document shows how I implemented secure communications and refactored the application to support integrity checks while following software security testing practices.

1) Client Summary and Software Requirements
Artemis Financial is a financial services company that needed help improving the security of their web application. Because the application handles sensitive financial information, the requirements were focused on strengthening confidentiality and integrity. In this project, the main issues I addressed were securing communication over the network (so data is protected in transit) and adding a way to verify data integrity so tampering or accidental changes can be detected.

2) What I Did Well and Why Secure Coding Matters
One thing I did well was implementing security improvements in a way that I could actually verify and explain. I added a SHA-256 hashing feature to generate a checksum for a unique data string and created a verification endpoint that re-generates the hash and confirms whether the checksum matches. I also updated the application configuration to use HTTPS (SSL/TLS) on port 8443 using a Java keystore so communication is encrypted instead of plain HTTP.

Secure coding matters because security issues can turn into major business problems, especially for a financial company. Even if an application “works,” weak security can lead to data exposure, loss of customer trust, compliance issues, and expensive recovery efforts. Writing secure software up front reduces risk and helps protect both the company and its customers.

3) Most Challenging or Most Helpful Part of the Vulnerability Assessment
The most challenging part was making sure each security step was correct and testable (for example, confirming HTTPS was running properly and that the checksum verification logic was consistent). The most helpful part was following a structured process with clear validation steps, because it made it easier to confirm my work and document the results.

4) How I Increased Layers of Security and What I Would Use in the Future
I increased layers of security by adding:
- Encryption in transit using HTTPS (SSL/TLS) with a keystore configuration
- Integrity verification using SHA-256 checksums and a verification endpoint

In the future, I would continue using a layered approach: secure communications by default (TLS), strong hashing for integrity, and security testing tools to identify weaknesses early. I would also use vulnerability scanning results and severity to decide what mitigations should be prioritized first.

5) How I Ensured Functionality and Security After Refactoring
To make sure the application stayed functional, I ran the refactored application and confirmed it executed without errors. To check for security issues after refactoring, I ran OWASP Dependency-Check on the project and reviewed the output report. Even though I did not change the dependencies as part of the refactor, the report was still important because it showed how third-party components can introduce risk and why security testing needs to be part of the development process.

6) Resources, Tools, and Practices That Helped Me
The most helpful tools and practices from this work were:
- Configuring HTTPS/SSL/TLS correctly in a Spring Boot application
- Using SHA-256 to generate checksums for integrity verification
- Running OWASP Dependency-Check and interpreting its report as part of security testing
- Re-testing after changes to confirm the software still runs and the security controls work as intended

7) What I Would Show Future Employers
From this assignment, I would show future employers that I can implement secure software practices in a real application and document my work clearly. This includes setting up secure communications (HTTPS), adding integrity checks (SHA-256 checksum + verification), and using security testing tools (dependency scanning) to support a secure development process.
