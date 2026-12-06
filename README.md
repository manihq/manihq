# Hi, I'm Mani 👋

**Android Engineer at Zoho** · Chennai, India

I build Android apps and libraries in Kotlin, and I care most about the parts users never see: architecture that
holds up as a codebase grows, offline-first data, background work that survives process death, and catching
performance regressions before they ship. Recently I've been building on-device AI and RAG features, Kotlin
Multiplatform apps and developer tooling for Android teams.

**What I focus on**

- **Architecture at scale:** modular Clean Architecture, api/impl feature modules, Gradle convention plugins, MVI/MVVM with unidirectional state
- **Offline-first and background work:** Room as the source of truth, Paging 3 `RemoteMediator`, WorkManager pipelines with progress, retry and cancellation
- **Performance and tooling:** Kotlin compiler plugins, KSP, Gradle plugins and CI gates for regressions
- **AI on mobile:** RAG pipelines, embeddings and vector search, streaming LLM responses, validated structured output, keeping API keys out of the APK
- **Kotlin Multiplatform:** shared domain and data layers with native Compose and SwiftUI UIs
- **Quality:** unit, Robolectric and Compose UI tests, coverage gates and CI on every push

### ⭐ Featured work

| Project | Highlights |
|---|---|
| [**DocMind**](https://github.com/manihq/DocMind) | AI document intelligence for Android. PDF/OCR ingestion with WorkManager, page-aware chunking, on-device and remote embeddings, cosine vector search over Room, and a RAG chat that streams answers with page-level citations and refuses when there's no evidence. Also generates summaries, flashcards and quizzes as validated JSON. A backend-proxy provider design keeps the Gemini key out of the APK. Compose, Koin, Room, Ktor, ML Kit, PdfBox. |
| [**TripMate**](https://github.com/manihq/TripMate) | Offline-first travel planner built with Kotlin Multiplatform. Shared core (domain, data, SQLDelight, Ktor) with a native Jetpack Compose UI on Android and a SwiftUI UI on iOS. Day-by-day itineraries, multi-currency budgets and cost splitting, with screenshots captured in CI on both platforms. |
| [**tech-radar**](https://github.com/manihq/tech-radar) | Reference for a multi-team Android codebase: api/impl feature modules, Gradle convention plugins, Paging 3 `RemoteMediator`, MVI in Compose, ADRs and a Kover coverage gate. |
| [**performance-guard**](https://github.com/manihq/performance-guard) | Catches function-level performance regressions in CI. Annotate a function, and a Kotlin compiler plugin times it during tests; the Gradle plugin compares p95 latency with a committed baseline and fails the build when it regresses. |
| [**Beacon**](https://github.com/manihq/Beacon) | Lightweight analytics SDK: SQLite-first event storage, batching and WorkManager uploads with backoff. Published on JitPack. |
| [**expense-tracker**](https://github.com/manihq/expense-tracker) | Conversational expense agent: LLM tool calling turns "Log $45 lunch with client" into a categorised, budget-checked record. Streaming SSE replies, Room, biometric lock. |

### 📦 Libraries and tools

| Library | What it does |
|---|---|
| [performance-guard](https://github.com/manihq/performance-guard) | Kotlin compiler plugin + KSP + Gradle plugin for performance baselines in CI |
| [Beacon](https://github.com/manihq/Beacon) | Offline-safe analytics SDK with batching and background upload |
| [ThreadScope](https://github.com/manihq/threadscope) | Thread and coroutine monitoring SDK (in progress) that labels every event as observed or inferred |
| [OtpView](https://github.com/manihq/OtpView) | OTP input for Jetpack Compose and Views: paste-aware, auto-focus, custom cells, SMS autofill |

<details>
<summary><b>More projects</b></summary>

| Project | What it is |
|---|---|
| [ai-chat-android](https://github.com/manihq/ai-chat-android) | AI chat client in Jetpack Compose with MVVM, Retrofit and DataStore |
| [ai-chat-backend](https://github.com/manihq/ai-chat-backend) | FastAPI backend for the chat app: JWT auth, conversations and LLM calls |
| [Ktor](https://github.com/manihq/Ktor) | Customer REST API in Ktor 3 with a layered design, validation, consistent errors and route tests |
| [SoundsSphere](https://github.com/manihq/SoundsSphere) | Music player app for Android, built from a Figma design |
| [XChange](https://github.com/manihq/XChange) | Android app using Google's Gemini API |
| [To-Do](https://github.com/manihq/To-Do) | Task manager app for Android in Kotlin |

</details>

### 🛠️ Tech

**Android:**
![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=flat&logo=kotlin&logoColor=white)
![Jetpack Compose](https://img.shields.io/badge/Jetpack_Compose-4285F4?style=flat&logo=jetpackcompose&logoColor=white)
![Kotlin Multiplatform](https://img.shields.io/badge/Kotlin_Multiplatform-7F52FF?style=flat&logo=kotlin&logoColor=white)
![Coroutines & Flow](https://img.shields.io/badge/Coroutines_&_Flow-7F52FF?style=flat&logo=kotlin&logoColor=white)
![Room](https://img.shields.io/badge/Room_/_SQLDelight-003B57?style=flat&logo=sqlite&logoColor=white)
![WorkManager](https://img.shields.io/badge/WorkManager-3DDC84?style=flat&logo=android&logoColor=white)
![Hilt / Koin](https://img.shields.io/badge/Hilt_/_Koin-2196F3?style=flat&logo=android&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat&logo=openjdk&logoColor=white)

**Architecture and quality:**
![Clean Architecture](https://img.shields.io/badge/Clean_Architecture-555555?style=flat)
![MVI / MVVM](https://img.shields.io/badge/MVI_/_MVVM-555555?style=flat)
![Modularization](https://img.shields.io/badge/Modularization-555555?style=flat)
![Gradle](https://img.shields.io/badge/Gradle_plugins-02303A?style=flat&logo=gradle&logoColor=white)
![KSP](https://img.shields.io/badge/KSP_/_compiler_plugins-7F52FF?style=flat&logo=kotlin&logoColor=white)
![Testing](https://img.shields.io/badge/JUnit_·_MockK_·_Turbine_·_Robolectric-25A162?style=flat)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat&logo=githubactions&logoColor=white)

**Networking, AI and backend:**
![Ktor](https://img.shields.io/badge/Ktor-087CFA?style=flat&logo=ktor&logoColor=white)
![Retrofit](https://img.shields.io/badge/Retrofit_/_OkHttp-48B983?style=flat&logo=square&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini_/_LLM_APIs-8E75B2?style=flat&logo=googlegemini&logoColor=white)
![ML Kit](https://img.shields.io/badge/ML_Kit-4285F4?style=flat&logo=google&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-DD2C00?style=flat&logo=firebase&logoColor=white)
![SwiftUI](https://img.shields.io/badge/SwiftUI-F05138?style=flat&logo=swift&logoColor=white)
![Python](https://img.shields.io/badge/Python_/_FastAPI-3776AB?style=flat&logo=python&logoColor=white)

### 🧩 Problem solving

I solve data structures and algorithms problems regularly on [LeetCode](https://leetcode.com/dareitnot54/).

### 📫 Find me

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/mani-ramesh)
[![X](https://img.shields.io/badge/@ManiR1832-000000?style=flat&logo=x&logoColor=white)](https://x.com/ManiR1832)
[![LeetCode](https://img.shields.io/badge/LeetCode-FFA116?style=flat&logo=leetcode&logoColor=black)](https://leetcode.com/dareitnot54/)
![Discord](https://img.shields.io/badge/Discord-mark__19__.-5865F2?style=flat&logo=discord&logoColor=white)

Discord: `mark_19_.`
