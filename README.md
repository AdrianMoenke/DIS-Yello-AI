# Capstone Project: Interactive Systems (Team 2 Prototype)

> **Testing Note:** To test the prototype, follow the instructions in the presentation. The live prototype uses predefined, generic responses rather than dynamic AI endpoints.

> **Contributor Note:** This was a Group Project containing 5 people in the course Designing Interactive Systems at KIT.

---

## 1. Landing Page Guidance & Highlights

### Feature #1: Initial Support & Accessibility Highlight
* **Purpose:** Highlights essential support and accessibility tools immediately upon page load without cluttering the screen.
* **How to Test:**
  1. Open or refresh the landing page.
  2. Observe the bottom-right corner: a subtle visual pulse focuses on the **Accessibility** and **Chatbot** icons.
  > *Note: This animation runs only once on initial load.*

### Feature #2: "Tarif zusammenstellen" Focus
* **Purpose:** Provides non-intrusive guidance to direct users to the tariff calculator when hesitation is detected.
* **How to Test:**
  1. Open the Nora Chatbot
  2. Click on **Tarif zusammenstellen** button and it will highlight the section for you

---

## 2. Guided Chatbot Workflows

### Feature #3: "Umzug melden" Guided Walkthrough
* **Purpose:** Guides users through complex relocation workflows via conversational assistance.
* **How to Test:**
  1. Open the chat window via the bottom-right icon.
  2. Select the quick-action button **📦 Umzug melden**.
  3. The chatbot will navigate directly to the relocation form while explaining each step in real time.

### Feature #4: "Strom und Gas kombinieren" Walkthrough
* **Purpose:** Demonstrates combined tariff options through synchronized navigation and visual cues.
* **How to Test:**
  1. Click on "Strom und Gas kombinieren" found on the landing page navigation.
  2. The page automatically scrolls and highlights the *"Kombipower: Strom und Gas von Yello"* section before initiating setup.

### Feature #5: Contextual Term Explanation
* **Purpose:** Allows users to query unfamiliar terms directly from the page.
* **How to Test:**
  1. Highlight any text of interest on the page.
  2. Select **'Nora fragen'** from the context menu.
  3. The bot opens with a relevant, predefined explanation.

### Feature #6: Human Support Escalation
* **Purpose:** Provides a direct bridge from automated support to human agents.
* **How to Test:**
  1. Open the chatbot window.
  2. Locate and click the phone number link to initiate human support routing *(demo only; calls are inactive)*.

---

## 3. Inline Transparency & Hesitation Support

### Feature #7: Extended Explanations & Price Breakdown
* **Purpose:** Offers verifiable background facts and transparent price data inline.
* **How to Test:**
  * **Tooltips:** Hover over the `(i)` icon next to **PLZ** to view location-based cost context (*"Dein Preis hängt vom Standort ab."*).
  * **Sustainability Data:** Click **"Mehr erfahren ∨"** under sections like *"100 % grüner Strom"* to expand energy origin data.
  * **Sticky Header:** Review the persistent cost indicator (e.g., `ca. 43,24 € / Monat`) during checkout progression.

### Feature #8: Inactivity / Hesitation Prompts (Order Form)
* **Purpose:** Suggests contextual Q&As when a user appears stuck on a specific input field.
* **How to Test:**
  1. Select a tariff and proceed to the **Order Form**.
  2. Click into any input field and pause without typing.
  3. After a brief delay, targeted assistance prompts will appear addressing common questions for that field.

---

## 4. Accessibility Suite

Click the **Accessibility Icon** in the bottom-right corner to open the accessibility control panel.

### Read Aloud (Screen Reader)
* **Enable:** Click **'Vorlesen aktivieren'**, then hover over any text or image to hear its content/alt text.
* **Disable:** Click **'Vorlesen deaktivieren'**.
* **Technical Note:** Uses the native browser speech synthesis API rather than cloud-hosted voices (such as ElevenLabs used in the presentation video).

### High Contrast Mode
* **Enable:** Click **'Hoher Kontrast'**.
* **Disable:** Click **'Kontrast normal'**.

### Font Scaling
* **Increase:** Click **'A+'** to enlarge text.
* **Decrease:** Click **'A-'** to reduce text size.
