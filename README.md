# 🥦 NutriKids Agentic AI Platform — Official NitroStack MCP Server

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![NitroStack Framework](https://img.shields.io/badge/NitroStack-Official_MCP-7F77DD.svg)](https://nitrostack.ai)
[![Node.js](https://img.shields.io/badge/Node.js-v20+-green.svg)](https://nodejs.org)

NutriKids is a production-ready, clinical-grade pediatric intelligence layer powered by **NitroStack MCP Server**, **Express.js**, and **Next.js**. It assists parents and pediatricians by analyzing growth Z-scores against exact WHO reference tables, evaluating clinical symptoms, auto-chaining food intelligence, and generating personalized Indian meal plans.

---

## 🌟 Architecture Overview

```
                          ┌────────────────────────────────┐
                          │    Next.js Web Frontend        │
                          │   (http://localhost:3000)      │
                          └───────────────┬────────────────┘
                                          │ POST /api/chat
                                          ▼
                          ┌────────────────────────────────┐
                          │     Express.js API Backend     │
                          │   (http://localhost:5000)      │
                          └───────────────┬────────────────┘
                                          │ POST /api/mcp/supervisor/chat
                                          ▼
                          ┌────────────────────────────────┐
                          │   NitroStack MCP Server        │
                          │   (http://localhost:4000)      │
                          └───────────────┬────────────────┘
                                          │
                 ┌────────────────────────┼────────────────────────┐
                 ▼                        ▼                        ▼
        ┌────────────────┐       ┌────────────────┐       ┌────────────────┐
        │   Growth MCP   │       │  Medical MCP   │       │    Food MCP    │
        │ (WHO Z-Scores) │       │ (Symptoms/RDA) │       │ (5-Meal Plans) │
        └────────────────┘       └────────────────┘       └────────────────┘
```

### 🧩 MCP Server Modules

1. **Supervisor Agent (`supervisor.module.ts`)**:
   - **Additive Intent Classifier**: Detects Growth, Medical, and Food intents simultaneously.
   - **Priority Execution Planner**: Executes modules in strict clinical order: Medical MCP -> Growth MCP -> Food MCP.
   - **Clinical Reconciliation Layer**: Reconciles active clinical symptoms (appetite loss, fatigue) with static normal WHO growth percentiles.
   - **Session Context Memory**: Persists age, gender, height, weight, dietary style, food allergies, and dislikes across multi-turn chats.

2. **Growth MCP (`growth.module.ts`)**:
   - Computes exact WHO Height-for-Age, Weight-for-Age, and BMI-for-Age Z-scores for boys & girls (ages 2–18).
   - Generates `growthHealthScore` (0–100) and `growthRiskLevel` (`Low Risk`, `Moderate Risk`, `High Risk`).

3. **Medical MCP (`medical.module.ts`)**:
   - Evaluates symptoms (`fatigue`, `pallor`, `constipation`, `poor appetite`) against clinical conditions like Pediatric Anemia or Functional Constipation.
   - Calculates target nutrient gaps and immediate recommendations.

4. **Food MCP (`food.module.ts`)**:
   - Generates personalized Indian 5-meal daily plans (Breakfast, Mid-Morning Snack, Lunch, Evening Snack, Dinner, Bedtime).
   - Handles **Milk Refusal / Dairy Allergies**: Excludes cow's milk/paneer and substitutes high-calcium non-dairy alternatives (ragi, tofu, sesame, amaranth, fortified almond/soy milk).
   - Lists explicit **Foods to Avoid & Substitutions**, **Biochemical Rationale**, and **Pediatric Consultation Red Flags**.

---

## 🚀 Quick Start & Installation

### Prerequisites
- **Node.js**: `v20.12.1` or higher
- **npm**: `v10.0.0` or higher

### 1. Environment Setup
Copy `.env.example` to `.env` in `nutrikids-mcp`:
```bash
cp .env.example .env
```

Ensure `.env` contains:
```env
PORT=4000
HOST=localhost
NITRO_LOG_LEVEL=info
NITROSTACK_APP_MODE=openai
MCP_TRANSPORT_TYPE=dual
ENABLE_CORS=true
BACKEND_URL=http://localhost:5000
```

### 2. Service Startup

#### Terminal 1: NitroStack MCP Server (Port 4000)
```bash
cd nutrikids-mcp
npm install
npm run build
npm run start
```

#### Terminal 2: Express Backend (Port 5000)
```bash
cd backend
npm install
npm run dev
```

#### Terminal 3: Next.js Frontend (Port 3000)
```bash
cd frontend
npm install
npm run dev
```

---

## 🧪 Verification & API Examples

### Chat Request (`POST http://localhost:5000/api/chat`)

```json
{
  "message": "My child is 6 years old, 115 cm tall, weighs 20 kg, has poor appetite and often feels tired. Is growth normal and suggest a meal plan."
}
```

### Sample Response Output

```json
{
  "success": true,
  "intent": "mixed",
  "selectedMcps": ["Medical MCP", "Growth MCP", "Food MCP"],
  "executionOrder": "Medical MCP -> Growth MCP -> Food MCP",
  "answer": "## 📌 Executive Summary\nAge: **6 years** | Height: **115 cm** | Weight: **20 kg** | Diet: **vegetarian**\n**Clinical Intent**: `[MEDICAL, GROWTH, FOOD]` | **Confidence**: **95% (High)**\n\n## 📈 Growth Assessment\n- **Growth Health Score**: **100/100** (**Low Risk**)\n- **Stature Status**: **Normal Stature** (Height-for-Age Z-score: **-0.21**)\n- **BMI Classification**: **Healthy Weight** (BMI-for-Age Z-score: **-0.14**)\n\n## 🩺 Medical & Symptom Findings\n- **Clinical Severity**: `MODERATE`...\n\n## 🥗 Today's Personalised Meal Plan\n- 🌅 **Breakfast**: **Stuffed Besan & Paneer Chilla + Mint Chutney** (1 chilla / 80g)\n- 🍎 **Mid-Morning Snack**: **Carrot Halwa cooked in Milk & Ghee (Sugar-Free)** (3 tbsp / 50g)\n- 🍱 **Lunch**: **Palak Dal Khichdi + Fresh Curd + Lemon Squeeze** (1.5 cups / 200g)\n- 🌆 **Evening Snack**: **Sprouted Moong Salad with Lemon & Cucumber** (1/2 cup / 60g)\n- 🍲 **Dinner**: **Masoor Dal + 1 Soft Whole Wheat Roti + Lauki Sabzi** (1 cup / 180g)\n- 🌙 **Bedtime Option**: **Warm Turmeric Milk with Pinch of Black Pepper** (1 cup / 150ml)\n\n## 📚 Clinical Evidence & Guidelines\n- **ICMR-NIN 2024 Dietary Guidelines for Indians**\n- **WHO Child Growth Standards (2006)**"
}
```

---

## 🔒 Security & Environment Variables

All API keys and environment-specific credentials are strictly loaded via `.env` variables and excluded from source control (`.gitignore`).

---

## 📜 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.
