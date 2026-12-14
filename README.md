<h1 align="center">Hi, I'm Moe Yan Htun</h1>
<p align="center"><strong>Software Engineer · .NET & Flutter</strong><br />Building software for the people who run real businesses.</p>

<p align="center">
  <img src="https://img.shields.io/badge/.NET-Backend%20Development-512BD4?style=for-the-badge&amp;logo=dotnet&amp;logoColor=white" alt=".NET backend development" />
  <img src="https://img.shields.io/badge/Flutter-Mobile%20Development-02569B?style=for-the-badge&amp;logo=flutter&amp;logoColor=white" alt="Flutter mobile development" />
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/moe-yan-htun-73a8b2271/"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&amp;logo=linkedin&amp;logoColor=white" alt="Connect on LinkedIn" /></a>
  <a href="mailto:moeyan227970@gmail.com"><img src="https://img.shields.io/badge/Email-Let's%20Talk-EA4335?style=for-the-badge&amp;logo=gmail&amp;logoColor=white" alt="Send me an email" /></a>
  <a href="https://github.com/moeyanhtun-coding"><img src="https://img.shields.io/badge/GitHub-Follow-181717?style=for-the-badge&amp;logo=github&amp;logoColor=white" alt="Follow on GitHub" /></a>
</p>

---

## About me

I'm a **Mid-Level Software Engineer at Ant Tech Software Solution Co., Ltd.**, based in Myanmar. I build business applications with **ASP.NET Core, SQL Server, PostgreSQL, and Flutter**.

My work connects the details that make a business system useful: a roster that feeds attendance and payroll, a warehouse pick that updates stock and storage locations, or a production run that turns raw materials into finished goods.

I've independently developed applications across **HR, logistics, warehousing, production, online retail, and field reporting**, taking responsibility for database design, backend logic, user interfaces, reporting, and application integration.

- **Backend:** ASP.NET Core MVC and Web API, EF Core, Dapper, and SQL stored procedures.
- **Mobile:** Flutter applications with BLoC/Cubit, repository/use-case layers, and REST API integration.
- **Delivery:** Windows IIS deployment on AWS Lightsail-hosted servers and GitHub Actions with a self-hosted runner.
- **Education:** Higher National Diploma in Computing, Pearson UK.

## Highlights

- Delivered the agreed scope of **MBT's production, inventory, and sales system within two weeks** as the sole developer under an urgent deadline.
- Built warehouse reconciliation with **count snapshots, manager review, live-stock drift detection, and variance rebasing**.
- Connected **recruitment, employee records, duty rosters, attendance, overtime, and payroll** in one HR ecosystem.
- Developed Flutter workflows for **photo/GPS attendance** and **doctor-visit planning, check-in/out, and field reports**.
- Built a fishmeal factory workflow covering **material consumption, output, production costs, bag conversion, sales, and collections**.

## Selected projects

These summaries describe professional work I've delivered. They don't imply that the client source code is publicly available.

| Project | What I built |
| --- | --- |
| 🏭 **AntTechKZY** | Fishmeal production, costing, bag conversion & sales |
| 📦 **AMD** | Warehouse operations, fulfillment & stock reconciliation |
| 👥 **AntTechHR** | HR, attendance, payroll & Flutter employee app |
| 📱 **Otsuka** | Doctor-visit planning, GPS-assisted visits & field reports |
| 🛍️ **MenStore** | Online storefront, product variants & order management |
| ⚙️ **MBT** | Project-based production, inventory & sales |
| ✈️ **Luck Win** | International cargo, partial dispatch & collections |

**👇 Expand a project to explore its workflows and technical details.**

<details>
<summary><strong>🏭 AntTechKZY — Fishmeal Factory Operations</strong></summary>

**From raw-material receipt to production, packed stock, and customer collections.**

Developed a factory operations system for a fishmeal company's Myanmar branch, with separate flows for production stock and company-use supplies.

- Supplier- and vessel-linked purchases, goods receipt, and inventory activity records.
- Production runs with material inputs, start/end times, finished goods, by-products, and yield capture.
- Production cost breakdowns across materials, fuel, utilities, packaging, labor, and general expenses, including cost per kilogram.
- Multi-lot bulk-to-bag conversion with packaging-material consumption, maximum-bag checks, and residual stock.
- Fishmeal sales with Protein/TVBN fields, stock allocations, invoice-linked receipts, and outstanding reports.

**Stack:** ASP.NET Core MVC · SQL Server · EF Core · Dapper · jQuery/AJAX · ClosedXML · QuestPDF

</details>

<details>
<summary><strong>📦 AMD — Warehouse & Third-Party Logistics</strong></summary>

**Knowing what is in stock, where it is stored, and how it reaches the customer.**

Built connected warehouse and fulfillment workflows, including normal and rental stock, storage allocation, packaging, shipping, and service billing.

- Goods receipt, batch/serial and expiry tracking, multi-bin allocation, warehouse layout views, and barcode/QR labels.
- Order approval, partial picking, packing sessions, packaging-material usage, and shipment opening.
- Customer proof of delivery with signatures and supporting photographs.
- Warehouse transfers and stock-restoration paths for pick/package reversals.
- Assigned stock counts with approval, drift checks, variance rebasing, bin adjustments, and audit history.
- Quotation-to-invoice workflows, receivables reporting, and PDF/Excel documents.

**An engineering detail:** If stock changes between a physical count and approval, the adjustment can apply the counted variance to the current balance instead of overwriting newer movements.

**Stack:** ASP.NET Core MVC · SQL Server · EF Core · Dapper · SignalR · jQuery/AJAX · ClosedXML · QuestPDF

</details>

<details>
<summary><strong>👥 AntTechHR — HR, Attendance & Payroll</strong></summary>

**Connecting employee operations across an admin portal, API, mobile app, and web scanner.**

- Recruitment stages, employee onboarding, records, and departure workflows.
- Monthly duty rosters, shift-based attendance classification, cross-midnight handling, and automatic checkout.
- Attendance import, mobile photo/GPS capture, and expiring QR attendance sessions.
- Salary policies, monthly earnings/deductions, attendance-related rules, and configurable overtime.
- Bulk monthly payslips, hourly payroll for part-time employees, and PDF/Excel reporting.
- Flutter employee screens, token refresh/retry integration, device registration, and notifications.

**Stack:** ASP.NET Core MVC & Web API · SQL Server · EF Core · Dapper · Flutter · BLoC/Cubit · Dio · SignalR

</details>

<details>
<summary><strong>📱 Otsuka — Visit Planning & Field Reporting</strong></summary>

**Helping field representatives plan visits, record time, and document outcomes.**

Developed a Flutter application and supporting admin/API workflows for the Myanmar branch of a Japanese company.

- Doctor and facility records, facility-doctor mappings, and visit schedules.
- Client-side GPS proximity checks and navigation to assigned facilities.
- Visit check-in/out with server-recorded timestamps and duration calculations.
- Activity- and product-linked reports with rich-text notes and outcomes.
- Mobile PDF download/open and admin PDF/Excel reporting.
- BLoC state management, dependency injection, secure local token storage, and authentication-refresh integration.

**Stack:** Flutter · Dart · BLoC · GetIt · Dio · Geolocator · ASP.NET Core · SQL Server

</details>

<details>
<summary><strong>🛍️ MenStore — Online Store & Order Management</strong></summary>

**A customer storefront and an admin application connected through shared catalog and order data.**

- Product categories, galleries, related products, and dynamic variant combinations.
- Variant-specific pricing/images and a variant-aware session cart.
- Customer registration/login, current-price refresh, checkout, and transactional order creation.
- Customer order history/details and admin order review.
- Bank-transfer payment-proof upload, replacement, and manual approval/rejection.
- Shared media storage, blog/carousel management, and contact-inquiry capture.

**Stack:** ASP.NET Core MVC · PostgreSQL · EF Core/Npgsql · Dapper · Razor · JavaScript/jQuery

</details>

<details>
<summary><strong>⚙️ MBT — Project-Based Production, Inventory & Sales</strong></summary>

**Delivered the agreed scope within two weeks under an urgent deadline.**

- Project-linked purchasing, goods receipt, stock records, and material usage.
- Processing that consumes raw-stock inputs and creates output inventory.
- Purchase pricing with entered exchange rates and MMK conversion.
- Product/service sales, including materials associated with service lines.
- Customer/supplier cash-book entries, ledger integration, and project financial reporting.

**Stack:** ASP.NET Core MVC · SQL Server · EF Core · Dapper · Razor · jQuery/AJAX

</details>

<details>
<summary><strong>✈️ Luck Win — International Cargo & Delivery</strong></summary>

**Managing received items, partial dispatches, and outstanding customer payments.**

- Multi-item delivery vouchers with category-based percentage lookup, packaging/shipping charges, and discounts.
- Voucher-linked stock records, storage information, and item photographs.
- Customer-wise partial dispatch, remaining-stock updates, and dispatch reversal with stock restoration.
- Initial and subsequent payments, payment-status tracking, cash-book records, and dashboards.
- Printable delivery and dispatch vouchers.

**Stack:** ASP.NET Core MVC · SQL Server · EF Core · Dapper · jQuery/AJAX · QuestPDF

</details>

## Tech stack

<div align="center">

**Backend & Web**

<img src="https://skillicons.dev/icons?i=cs,dotnet,js,html,css,jquery,bootstrap&amp;theme=dark" alt="C#, .NET, JavaScript, HTML, CSS, jQuery and Bootstrap" />

**Mobile**

<img src="https://skillicons.dev/icons?i=dart,flutter&amp;theme=dark" alt="Dart and Flutter" />

**Database, Delivery & Tools**

<img src="https://skillicons.dev/icons?i=postgres,docker,git,github,githubactions,visualstudio,rider&amp;theme=dark" alt="PostgreSQL, Docker, Git, GitHub, GitHub Actions, Visual Studio and Rider" /></br>

<img src="https://img.shields.io/badge/SQL%20Server-CC2927?style=for-the-badge&amp;logoColor=white" alt="SQL Server" />
<img src="https://img.shields.io/badge/EF%20Core-512BD4?style=for-the-badge" alt="Entity Framework Core" />
<img src="https://img.shields.io/badge/Dapper-Data%20Access-374151?style=for-the-badge" alt="Dapper data access" />
<img src="https://img.shields.io/badge/IIS-Windows%20Server-0078D4?style=for-the-badge" alt="IIS on Windows Server" />

</div>

<details>
<summary><strong>🔎 More about my toolkit</strong></summary>

| Area | Technologies and practices |
| --- | --- |
| Backend | ASP.NET Core MVC, Web API, dependency injection, EF Core, Dapper |
| Databases | SQL Server, PostgreSQL, stored procedures, transactions, query/index work |
| Mobile | Flutter, BLoC/Cubit, GetIt, Dio, repository/use-case patterns, secure token storage |
| Web UI | Razor, jQuery, AJAX, Bootstrap, responsive layouts |
| Reports & integrations | QuestPDF, ClosedXML, SignalR, Firebase notifications, barcode/QR workflows |
| Deployment | IIS, Windows Server, AWS Lightsail-hosted applications, GitHub Actions, self-hosted runners |

</details>

## How I approach engineering

<details>
<summary><strong>Workflows, consistency, traceability & performance</strong></summary>

**Start with the workflow.** I work out how users receive, approve, consume, reverse, and report on data before connecting those actions in the application.

**Treat related updates as one operation.** Stock changes often affect document records, locations, capacity, and movement history. I use transactions and validation to keep those changes connected.

**Make changes traceable.** Status history, stock movements, document references, and approval records help users understand what happened and why.

**Reduce repeated work.** My implementation experience includes multi-result pagination, batch lookups, on-demand detail rendering, response compression, and static-asset caching.

**Keep learning from delivery.** Real projects continue to sharpen my understanding of concurrency, application security, testing, and deployment reliability.

</details>

## Career journey

| Period | Role |
| --- | --- |
| July–December 2025 | Junior Software Engineer, Ant Tech Software Solution Co., Ltd. |
| December 2025–Present | Mid-Level Software Engineer, Ant Tech Software Solution Co., Ltd. |

Alongside application development, I deploy ASP.NET applications to IIS on Windows servers hosted on AWS Lightsail. I've also set up automatic deployment from GitHub using a self-hosted GitHub Actions runner.

## Currently exploring

I'm deepening my knowledge of **ASP.NET Core architecture, automated testing, database concurrency, microservices, and CI/CD**, while continuing to build Flutter applications.

I'm interested in conversations about **.NET backend engineering, Flutter development, and business systems with complex workflows**.

## Let's connect

- **LinkedIn:** [Moe Yan Htun](https://www.linkedin.com/in/moe-yan-htun-73a8b2271/)
- **Email:** [moeyan227970@gmail.com](mailto:moeyan227970@gmail.com)
- **GitHub:** [@moeyanhtun-coding](https://github.com/moeyanhtun-coding)

---

<p align="center"><em>From a business requirement to the workflow people use every day.</em></p>
