# **Season 2: Cybersecurity**

## **MODULE 2: Information Gathering & Reconnaissance**

### **1. Introduction to Penetration Testing**

**Penetration Testing (Pentesting)** is an authorized security test used to identify and evaluate weaknesses in computer systems, networks and applications.

**Main objectives:**

- Find security vulnerabilities.
- Evaluate security controls.
- Identify potential risks.
- Recommend security improvements.

### **2. Understanding Information Gathering & Reconnaissance**

**Information Gathering:** The process of collecting information about a target.

**Reconnaissance:** The first stage of ethical hacking, where information about an authorized target is collected before security testing.

Examples of information:

- Domain names.
- IP addresses.
- DNS records.
- Websites.
- Technologies used.
- Publicly available contact information.

### **3. Types of Reconnaissance**

There are two main types:

**A. Passive Reconnaissance**

Collecting information without directly interacting with the target system.

Examples:

- Google searches.
- Public websites.
- Social media.
- WHOIS information.
- Public GitHub repositories.

**B. Active Reconnaissance**

Collecting information by directly interacting with the target system.

Examples:

- Authorized network scanning.
- Checking accessible services.
- Testing DNS configurations.

**Difference between Passive and Active**

| Passive                 | Active                     |
| ----------------------- | -------------------------- |
| No direct probing       | Direct interaction         |
| Uses public sources     | Tests target systems       |
| Usually less detectable | More likely to be detected |

### **4. Techniques for Gathering Information**

| Technique        | Purpose                                   |
| ---------------- | ----------------------------------------- |
| OSINT            | Open-source intelligence                  |
| WHOIS            | Domain registration information           |
| DNS Lookup       | Find DNS records                          |
| Google Search    | Find public information                   |
| IP Lookup        | Identify IP information                   |
| Email Research   | Find publicly available email information |
| Network Scanning | Identify exposed network services         |

**Useful tools:**

- Nmap – Network discovery and security auditing.
- WHOIS – Domain registration lookup.
- nslookup – DNS information.
- dig – DNS lookup tool.
- Maltego – Information relationship mapping.
- theHarvester – Public information gathering.

### **5. Google Hacking Database (GHDB)**

[Search Engine Hacks: What You Need to Know (Now) about Google Hacking](https://images.openai.com/static-rsc-4/CwzMXqMGaMdGjrJD496Dp7vfY6Dw1-z7YY4HF8WQtRMYho-FWXW5hETJ3HcthKOf95yexMoer7SZjxBUTuT3eu6D3JUAho9m7Kj-lUlyEoKD6bHJP6zQC0sPlOLVS4RFvQmX3dK4VBArpmkTHKFzw-fSmDW8ACnoJSgY7rfvypU?purpose=inline)

[itprotoday.com](https://www.itprotoday.com/vulnerabilities-threats/search-engine-hacks-what-you-need-to-know-now-about-google-hacking?utm_source=chatgpt.com)

**Google Hacking Database (GHDB)** is a collection of advanced Google search queries called Google dorks.

It helps security researchers identify publicly indexed information and possible security exposures.

Important Google search operators:

| Operator    | Purpose                  |
| ----------- | ------------------------ |
| `site:`     | Search within a website  |
| `filetype:` | Find specific file types |
| `intitle:`  | Search page titles       |
| `inurl:`    | Search URLs              |
| `intext:`   | Search page content      |

Safe examples:

```
site:example.com
```

Search a specific domain.

```
site:example.com filetype:pdf
```

Find publicly indexed PDF files on a domain you own or are authorized to assess.

### **6. Shodan Dorking**

[Shodan – What to Know About the Internet’s Most Dangerous Search Engine](https://images.openai.com/static-rsc-4/G2X2I4hj_AgI4xyB3fYMHiuunk6EkoADsaAdaapHlCIzA2P6zl3bLZBXjke3ACFDGCXLcZ6ESnhIp2ESSuA49k9Hc6i8dWWsH4NObw_yT_6F2gmVvKkBkRGXmCc4LkbkmPa0Rz-BP9MvdtDsCCFWf1dEkLxbMOXJ4jx09dN6Pec?purpose=inline)

[freecodecamp.org](https://www.freecodecamp.org/news/shodan-what-to-know-about-the-internets-most-dangerous-search-engine/?utm_source=chatgpt.com)

**Shodan** is a search engine for internet-connected devices and services.

It helps security professionals understand publicly exposed internet infrastructure.

Important filters:

| Filter      | Purpose                |
| ----------- | ---------------------- |
| `country:`  | Filter by country      |
| `city:`     | Filter by city         |
| `port:`     | Filter by network port |
| `org:`      | Filter by organization |
| `hostname:` | Filter by hostname     |
| `product:`  | Filter by product      |

Example for learning:

```
port:443 country:ET
```

Searches for indexed services using port 443 in Ethiopia. Only investigate systems you own or have permission to assess.

### **7. GitHub Dorking**

[Introducing an all-new code search and code browsing experience - GitHub Changelog](https://images.openai.com/static-rsc-4/qgdTGsOwCvuzm53xjoN6OIFbnU4DNPD98caaeBlvy8fuyXIz1PLQYcU35iMuEPLCAhryDs3H48fpkKoF8uCLOLB_kjEcySecdBvR5hhKGUtz7Lmf1tliLOKA7w2drAYRImzfw1e9lX0QhRjfAx0skBh81eu1yAMdX8aKs6u3YGA?purpose=inline)

[github.blog](https://github.blog/changelog/2022-11-09-introducing-an-all-new-code-search-and-code-browsing-experience/?utm_source=chatgpt.com)

**GitHub Dorking** is the use of advanced search operators to find specific information in publicly available GitHub repositories.

Important operators:

| Operator    | Purpose                        |
| ----------- | ------------------------------ |
| `user:`     | Search a user's repositories   |
| `repo:`     | Search a specific repository   |
| `language:` | Filter by programming language |
| `filename:` | Search by filename             |
| `path:`     | Search by file path            |

Safe examples:

```
user:octocat language:python
```

Searches Python code associated with a public GitHub user.

```
repo:octocat/Hello-World README
```

Searches for README-related content in a repository.

**Important:** Never use exposed passwords, API keys or tokens. If you discover a secret, report it responsibly.

### **8. Lab Class**

Beginner practical lab

Practice in your own environment or with intentionally designed training targets.

| Lab   | Activity                                        |
| ----- | ----------------------------------------------- |
| Lab 1 | Search for information about a practice domain. |
| Lab 2 | Perform a DNS lookup using `nslookup`.          |
| Lab 3 | Explore Google search operators.                |
| Lab 4 | Explore Shodan's documentation and filters.     |
| Lab 5 | Practice GitHub repository searches.            |
| Lab 6 | Write a reconnaissance report.                  |

**Sample reconnaissance report:**

- Target: Authorized practice domain
- Domain: example.com
- DNS information: Collected
- Public information: Collected
- Technologies: Identified where publicly available
- Findings: Documented
- Recommendations: Provided

## **Module 2 – Quick Revision**

Remember these important points:

1. Reconnaissance = Information collection.
2. Passive = No direct interaction with the target.
3. Active = Direct interaction with the target.
4. OSINT = Open-Source Intelligence.
5. GHDB = Google Hacking Database.
6. Shodan = Search engine for internet-connected devices.
7. GitHub Dorking = Advanced searching in GitHub.
8. Nmap = Network scanning tool.
9. WHOIS = Domain registration information.
10. DNS = Domain Name System.

