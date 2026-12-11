<div align="center">

<img src="./assets/banner.svg" alt="Muthu Krishnan R, QA Engineer at Talview. I test beyond the happy path." width="100%" />

<br/><br/>

[![Portfolio](https://img.shields.io/badge/Portfolio-muthukrishnan--portfolio.vercel.app-b46cff?style=for-the-badge&logo=vercel&logoColor=white&labelColor=1a102a)](https://muthukrishnan-portfolio.vercel.app/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white&labelColor=1a102a)](https://www.linkedin.com/in/muthu-krishnan-6135ab322/)
[![Email](https://img.shields.io/badge/Email-mkmuthu245%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white&labelColor=1a102a)](mailto:mkmuthu245@gmail.com)

</div>

## 👋 About me

I'm a **QA Engineer at [Talview](https://talview.com)** in Bangalore. I test web applications and the APIs behind them, and I don't stop at the happy path: I look for the edge cases, the confusing states, and the responses that look fine but aren't.

- 🔍 **Day to day:** functional, regression and end-to-end testing; GraphQL query and mutation validation through Hasura; clear, reproducible defect reports.
- 📈 **A typical week:** 300+ test cases executed and 25–27 defects reported.
- 🌱 **Learning now:** test automation with **Playwright** (and Selenium), plus AI-assisted testing workflows.
- 🎓 **Background:** B.Sc. Computer Science, Sathyabama Institute of Science and Technology.

## 🧭 Where I test

| Domain | What I validate |
| :--- | :--- |
| 💳 **Payments** | Payment flows, gateway integrations, invoices, taxes, coupons, UI vs. backend mismatches |
| 📝 **Assessment & proctoring** | Candidate journeys, question behavior, proctoring events, submissions and results |
| 📅 **Scheduling** | Slot availability, booking and rescheduling, timezone conversion, capacity, recurring occurrences |
| 🔌 **GraphQL / Hasura APIs** | Arguments and input types, schema rules, auth headers and permissions, error payloads |

## 🧪 Featured case study: GraphQL errors behind HTTP 200

A GraphQL API can answer **`200 OK`** and still fail. The error sits inside the response body:

```http
HTTP/1.1 200 OK

{
  "errors": [{ "message": "expecting a value for non-nullable variable: \"assessment_id\"",
               "extensions": { "code": "validation-failed" } }],
  "data": null
}
```

A test that only checks the status code passes when it should fail. My approach: run a valid baseline, read the status **and** the `data` and `errors` fields together, change one input at a time, compare against the schema, and file a defect with the full payload.

**[Read the full case study →](https://muthukrishnan-portfolio.vercel.app/project)**

## 🛠️ Toolbox

**Testing & APIs**<br/>
![GraphQL](https://img.shields.io/badge/GraphQL-E10098?style=flat-square&logo=graphql&logoColor=white)
![Hasura](https://img.shields.io/badge/Hasura-1EB4D4?style=flat-square&logo=hasura&logoColor=white)
![Postman](https://img.shields.io/badge/Postman-FF6C37?style=flat-square&logo=postman&logoColor=white)
![Bruno](https://img.shields.io/badge/Bruno-F4AA41?style=flat-square&logo=bruno&logoColor=black)
![Chrome DevTools](https://img.shields.io/badge/Chrome_DevTools-4285F4?style=flat-square&logo=googlechrome&logoColor=white)

**Automation (learning)**<br/>
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white)
![Selenium](https://img.shields.io/badge/Selenium-43B02A?style=flat-square&logo=selenium&logoColor=white)
![Puppeteer](https://img.shields.io/badge/Puppeteer-40B5A4?style=flat-square&logo=puppeteer&logoColor=white)

**Languages**<br/>
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white)

**Test management, tracking & tools**<br/>
![Linear](https://img.shields.io/badge/Linear-5E6AD2?style=flat-square&logo=linear&logoColor=white)
![TestRail](https://img.shields.io/badge/TestRail-65C179?style=flat-square&logoColor=white)
![Tuskr](https://img.shields.io/badge/Tuskr-6C5CE7?style=flat-square&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)

## 📌 Projects

| Project | What it is |
| :--- | :--- |
| 🌐 **[my-portfolio](https://github.com/Muthukrishnan-R/my-portfolio)** | My portfolio site, built with React 19 and Vite, with its own automated test suite. **[Live →](https://muthukrishnan-portfolio.vercel.app/)** |
| 🎭 **Playwright test automation** | End-to-end regression suites in JavaScript: Page Object Model, combined API and UI assertions, headless cross-browser runs. *(In progress)* |
| ♻️ **LitterVision** | Real-time litter, licence plate and face detection with YOLOv5 and PaddleOCR, with a React dashboard and SQLite records. |

## 🤝 Let's connect

I'm happy to talk about QA, API testing and test automation. The quickest way to reach me is **[mkmuthu245@gmail.com](mailto:mkmuthu245@gmail.com)** or **[LinkedIn](https://www.linkedin.com/in/muthu-krishnan-6135ab322/)**.

<div align="center">
<br/>
<sub><i>"Testing beyond the happy path to build software people can trust."</i></sub>
</div>
