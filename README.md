# Hi, I'm Maahnoor Rajan

I'm a second-year Computer Science student interested in building useful software and learning how to test it. My projects use JavaScript, Node.js, Supabase, Python, Django, and relational databases.

## Selected projects

| Project | What it does | Stack | Explore |
| --- | --- | --- | --- |
| **Chemistry Atlas** | Chemistry learning in Kyrgyz, Russian, and English, with teacher/student demos, quizzes, and saved notebooks | JavaScript · Node.js · Supabase · PostgreSQL · Vercel | [Live website](https://chemistry-atlas-delta.vercel.app/?lang=en) · [Source](https://github.com/MaahnoorRajan/chemistry-atlas) |
| **Fasal Ki Raah** | Farm-to-market transport planning and shared vehicle-space reservations for smallholder farmers | Python · Django · SQLite | [Source and offline demo](https://github.com/MaahnoorRajan/fasal-ki-raah) |
| **Java Club Management System** | Console workflows for clubs, members, activities, and reports | Java · OOP | [Source](https://github.com/MaahnoorRajan/java-club-management-system) |
| **Smart Dorm Map** | Room availability and reservation interface | Python · Tkinter | [Source](https://github.com/MaahnoorRajan/Smart-Dorm-Map) |
| **Web and Internet Technology Labs** | Coursework covering forms, CRUD, sessions, and cookies | HTML · CSS · PHP · MySQL | [Source](https://github.com/MaahnoorRajan/web-internet-technology-labs) |

## Project spotlight: Chemistry Atlas

[Chemistry Atlas](https://github.com/MaahnoorRajan/chemistry-atlas) brings video lessons, experiment guides, observation tables, and five-question quizzes into one learning workflow. Teachers can assign work and review student progress. Students can use class codes, record observations, and complete released quizzes.

The [deployed website](https://chemistry-atlas-delta.vercel.app/?lang=en) includes isolated teacher and student demos, so you can explore both roles without creating an account. This project helped me practise Google authentication with PKCE, server-side authorization, persistent PostgreSQL records, multilingual interfaces, and deployment. Chemistry content and translations still need educator review before formal classroom adoption.

## Project spotlight: Fasal Ki Raah (فصل کی راہ)

[Fasal Ki Raah](https://github.com/MaahnoorRajan/fasal-ki-raah) is a farm-to-market transport prototype for smallholder farmers in Pakistan. It matches a crop shipment with available vehicle space, compares shared freight with hiring a whole pickup, and estimates what a farmer would take home after fees and unsold produce.

The latest local build includes a guided practice shipment. Visitors can try both roles without an account and follow the handover using an Urdu quick guide or a narrated walkthrough with Urdu subtitles.

In the local Django prototype, farmers can find matching trips, request space, and see whether a driver accepted. Driver acceptance reserves capacity and updates what other farmers can find. The local booking flow also supports cancellation with capacity release, driver-recorded collection, sender-confirmed delivery, and a history of status changes. The [downloadable offline demo](https://github.com/MaahnoorRajan/fasal-ki-raah/blob/main/Open%20Fasal%20Ki%20Raah.html) uses fictional trips and rates; reservations are for the local demo.

The price-reference page includes 681 public observations from Kaggle and the World Bank, with dates, price types, original units and filters. The project includes a deployment package using Waitress and WhiteNoise, with database backups and a readiness endpoint. Public hosting is still pending.

I'm using this project to practise modelling real workflows, validating forms, working with SQLite, and writing tests for matching and permissions.

I'm interested in software development and data analysis internships. This profile is a record of what I'm building and learning.
