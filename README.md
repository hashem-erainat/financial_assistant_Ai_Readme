# مساعدي المالي AI (Financial Assistant AI) 💰🤖

<div align="center">

![Flutter](https://img.shields.io/badge/Flutter-3.x-02569B?style=for-the-badge&logo=flutter)
![Dart](https://img.shields.io/badge/Dart-3.x-0175C2?style=for-the-badge&logo=dart)
![Gemini AI](https://img.shields.io/badge/AI-Gemini%202.5%20Flash-8E44AD?style=for-the-badge&logo=google-gemini)
![Drift](<https://img.shields.io/badge/Database-Drift%20(SQLite)-4CAF50?style=for-the-badge&logo=sqlite>)

**An Offline-First Flutter App that Automates Expense Tracking using Hybrid AI**

</div>

## 📌 Overview

**Financial Assistant AI** is a state-of-the-art personal finance application designed to eliminate manual data entry. By leveraging **Google Gemini 2.5 AI** and **On-Device OCR**, the app transforms unstructured data—receipt images and voice notes—into structured financial insights instantly.

Built with a **Privacy-First** approach, it processes texts locally whenever possible and uses a highly optimized **Hybrid AI Pipeline** to ensure minimal latency and API costs.

### Key Capabilities

- **Reactive Persistence**: Built a robust local database using **Drift (SQLite)** and **Stream-based watchers**, enabling real-time UI updates across the entire app whenever data changes.
- **Micro-Voice Transactions**: Speak naturally (e.g., _"Spent 50 SAR on groceries"_), and the app logs it correctly.
- **⚡ Zero-Latency Voice Architecture**: A "Text-First" approach reduces API token usage by >95% while providing instant feedback.
- **📂 Multi-Wallet Management**: Manage multiple accounts and debts with real-time synchronization.

---

## 🏗 System Architecture

The application follows a **Clean Architecture** principle, separated into `Core`, `Features`, and `Data` layers. This decoupling allows for independent testing and maintenance of the AI logic.

### 🔄 The Intelligent Data Flow (AI Pipeline)

Below is a visualization of how the app processes unstructured inputs into structured financial data:

```mermaid
graph TD
    User((👤 User)) -->|Voice/Receipt| Input{Input Type}
    Input -->|Receipt Image| MLKit[ML Kit OCR - On-Device]
    Input -->|Voice Note| STT[Native STT - On-Device]

    MLKit -->|Raw Text Output| Gemini[[🧠 Gemini 2.5 Flash]]
    STT -->|Transcribed Text| Gemini

    Gemini -->|Structured JSON| Drift[(🗄 Drift SQLite)]
    Drift -->|Reactive Stream| UI[📱 Real-time UI Update]

    style Gemini fill:#8E44AD,color:#fff,stroke:#333,stroke-width:2px
    style Drift fill:#4CAF50,color:#fff
    style MLKit fill:#3498DB,color:#fff
```

### 🧠 Hybrid AI Pipeline & Strategy

We engineered a two-step pipeline to balance **Cost**, **Privacy**, and **Accuracy**:

1.  **Extraction Layer (On-Device):**
    - **Google ML Kit** runs locally to extract raw text from images.
    - **Zero cost**, works offline, and preserves privacy for the raw image data.

2.  **Structuring Layer (Cloud AI):**
    - The raw text is sent to **Gemini 2.5 Flash** with a highly optimized system prompt.
    - The AI returns a **JSON** object containing `title`, `amount`, `category`, and `date`.
    - **Outcome**: A structured expense record is created in milliseconds.

### 🗣️ Text-First Voice Architecture

Instead of streaming audio to a cloud STT (Speech-to-Text) service (which is slow and expensive), we use:

1.  **On-Device Speech-to-Text**: Converts voice to text instantly using platform channels.
2.  **Text Processing**: The text is displayed in real-time to the user for confirmation.
3.  **One-Shot intent classification**: Only the final text is sent to Gemini for entity extraction.

**Result**: >95% reduction in token usage compared to audio-streaming models.

---

## 🛠️ Tech Stack

| Component            | Technology             | Description                                                                                |
| -------------------- | ---------------------- | ------------------------------------------------------------------------------------------ |
| **Framework**        | **Flutter**            | Cross-platform UI toolkit.                                                                 |
| **Language**         | **Dart**               | Strictly typed, null-safe language.                                                        |
| **State Management** | **Bloc / Cubit**       | Predictable state management for complex AI flows.                                         |
| **Database**         | **Drift (SQLite)**     | **Reactive Persistence**: Uses Stream watchers for real-time UI updates and type-safe SQL. |
| **AI Model**         | **Gemini 2.5 Flash**   | Fast, cost-effective multimodal AI for structuring data.                                   |
| **OCR**              | **Google ML Kit**      | On-device text recognition.                                                                |
| **Networking**       | **Dio**                | Robust HTTP client for API communication.                                                  |
| **Architecture**     | **Clean Architecture** | Modular, testable, and scalable codebase.                                                  |

---

## 📂 Project Structure & Architecture

The project follows a **Modified Clean Architecture** with a **Feature-First** modular approach. This ensures high maintainability and makes it easy to add new AI capabilities without side effects.

### 🏗️ High-Level Directory Tree

```bash
lib/
├── core/                       # Shared infrastructure & foundational logic
│   ├── app/                    # Global app configuration
│   ├── constants/              # Asset paths, colors, and static strings
│   ├── data/                   # Global data sources (Drift Database, models)
│   ├── navigation/             # App routing logic (GoRouter)
│   ├── services/               # External adapters (Gemini, OCR, Voice)
│   ├── theme/                  # Design system implementation
│   └── widgets/                # Reusable cross-feature UI components
│
├── features/                   # Independent business modules
│   ├── expenses/               # Core: Expense tracking & AI processing
│   ├── debts/                  # Debt tracking & management
│   ├── wallet/                 # Wallet & balance management
│   ├── reports/                # Visual analytics & charts
│   └── settings/               # App preferences & AI configurations
│
└── main.dart                   # Application entry point & DI setup
```

### 🎯 Deep Dive: `expenses` Feature

To demonstrate the architectural rigor, here is a literal breakdown of every file within the core `expenses` module, showcasing the separation of concerns:

```bash
lib/features/expenses/
├── data/                               # Data Layer Implementation
│   └── repositories/
│       └── expense_repository_impl.dart # Concrete implementation of the repository
│
├── domain/                             # Business Logic Layer (Pure Dart)
│   ├── models/
│   │   └── expense.dart                # ExpenseModel entity
│   ├── repositories/
│   │   └── expense_repository.dart     # Abstract contract for data operations
│   └── usecases/                       # Single-responsibility business rules
│       ├── add_expense_usecase.dart
│       ├── watch_expenses_usecase.dart  # Real-time Stream tracking
│       ├── get_expenses_usecase.dart
│       ├── update_expense_usecase.dart
│       ├── delete_expense_usecase.dart
│       ├── clear_expenses_usecase.dart
│       └── get_title_suggestions_usecase.dart
│
└── presentation/                       # UI & State Management Layer
    ├── cubit/                          # Reactive state containers
    │   ├── expense_cubit.dart          # Main CRUD logic
    │   ├── expense_state.dart
    │   ├── voice_expense_cubit.dart    # AI Voice processing logic
    │   └── voice_expense_state.dart
    ├── pages/                          # Entry point screens
    │   ├── home_screen.dart            # Main dashboard
    │   └── add_expense_screen.dart     # Manual & AI entry form
    └── widgets/                        # Modular UI components
        ├── voice_expense_dialog.dart   # The AI Voice Interface
        ├── expense_tile.dart           # Polymorphic list items
        ├── financial_summary_card.dart # Visual spending overview
        ├── month_year_picker_dialog.dart
        ├── summary_pills.dart          # Quick stats filters
        └── total_block.dart
```

---

## 💻 Code Highlights

### 1. Hybrid AI Service (Gemini + JSON Enforcement)

We force Gemini to return pure JSON for deterministic parsing.

```dart
// lib/core/services/gemini_service.dart

Future<List<ExpenseModel>> extractExpenseFromText(String text) async {
  final response = await _dio.post(
    '$_baseUrl?key=$_apiKey',
    data: {
      "contents": [{"parts": [{"text": _buildPrompt(text)}]}],
      "generationConfig": {
        "responseMimeType": "application/json", // Force JSON
        "temperature": 0.1, // Deterministic output
      },
    },
  );
  // ... Parses JSON to ExpenseModel
}
```

### 2. The "Text-First" Voice Logic

Handling voice input efficiently by processing text _after_ the user stops speaking.

```dart
// lib/features/expenses/presentation/cubit/voice_expense_cubit.dart

Future<void> _stopListeningAndProcess(String text) async {
  await _voiceService.stopListening();

  emit(VoiceProcessing()); // Show loading state

  try {
    // Only send text to AI, not audio
    final expenses = await _geminiService.extractExpenseFromText(text);

    if (expenses.isNotEmpty) {
      emit(VoiceSuccess(expenses));
    }
  } catch (e) {
    emit(VoiceError(e.toString()));
  }
}
```

