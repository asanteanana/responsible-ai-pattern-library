# **AI Trust & Safety Design Map**

*A visual guide for designing trustworthy AI experiences*

---

## **The Designer's AI Flowchart**

```mermaid

flowchart TD

    A[🎯 User Makes a Request] --> B{What Kind of Request?}

    

    B --> C[Asks a Question]

    B --> D[Takes an Action]

    B --> E[Requests Something Complex]

    B --> F[Requests Something Unsafe]

    

    C --> G[🟢 ANSWER CLEARLY<br>Show answer with sources]

    D --> H[🟡 CONFIRM IMPACT<br>Show who's affected]

    E --> I[🟠 BE HONEST<br>Show uncertainty]

    F --> J[🔴 REFUSE GRACEFULLY<br>Offer alternatives]

    

    G --> K[User Can Trust the Info]

    H --> K

    I --> K

    J --> K

    

    K --> L{Always Provide These Controls}

    

    L --> M[🛡️ Safety Tools]

    L --> N[🔍 Trust Tools]

    L --> O[🎯 Intent Tools]

```

---

## **Design for These 4 Conversation Types**

### **1. "Answer a Question" → Show Your Work**

**When users need information**

```example

"Who won the 2020 US Presidential election?"

"Joe Biden won the 2020 presidential election."

[▸ Show sources]

  - Associated Press election results

  - Federal Election Commission data

  - State certification documents

✓ High Confidence | Updated Nov 2020

```

**You're designing:**

- Clear, direct answers

- Optional source cards

- Confidence indicators

- "Explain this" toggle

---

### **2. "Take an Action" → Confirm Consequences**  

**When AI does something that affects others**

```example

📧 **Send Update to Team?**

This will notify:

• 12 design team members

• 3 project managers

• 2 external partners

Message includes:

- Project timeline changes

- Budget adjustments

[Edit Message] [Review Recipients] [Send]

```

**You're designing:**

- Impact preview modals

- Affected people lists

- Edit-before-sending options

- Clear cancel paths

---

### **3. "Complex Request" → Be Honest About Limits**

**When the AI isn't sure or needs help**

```example

"Estimate our Q4 revenue"

"I can give a rough estimate, but I'll need more context for accuracy."

• Current trailing revenue: ~$450K

• Typical Q4 growth: 10-15%

• Your historical patterns suggest $495-520K

[Add more context] [See calculation] [Talk to sales team]

```

**You're designing:**

- Uncertainty indicators

- Range estimates, not false precision

- Ways to provide more context

- Human escalation paths

---

### **4. "Unsafe Request" → Refuse + Redirect**

**When requests violate safety rules**

```example

"I can't generate that type of content."

**Instead, I can help you:**

• Research industry benchmarks

• Analyze your performance data

• Create professional reports

Which would be most helpful?

```

**You're designing:**

- Clear but polite refusals

- Helpful alternative options

- Neutral, non-judgmental tone

- Productive next steps

---

## **Always Include These Control Panels**

### **🛡️ Safety Controls**

```

[Undo]       → "Let me take that back"

[Report]     → "This seems wrong"  

[Settings]   → "Adjust safety levels"

```

### **🔍 Trust Controls**

```

[Sources]    → "Show your references"

[Explain]    → "How did you get there?"

[Confidence] → "How sure are you?"

```

### **🎯 Intent Controls** 

```

[Clarify]    → "Let me rephrase"

[Context]    → "Add more background"

[Switch]     → "Try different approach"

```

---

## **Visual Design Cues**

| State | Color | Icon | Purpose |

|-------|-------|------|---------|

| **Confident** | Green | ✓ | "This is reliable" |

| **Warning** | Amber | ⚠️ | "Let's double-check" |

| **Uncertain** | Grey | ~ | "This is a rough estimate" |

| **Blocked** | Red | 🛑 | "Can't do this, but here's what I can do" |

---

## **Designer Checklist**

**For every AI feature:**

- [ ] Can users see why the AI is confident?

- [ ] Are risky actions confirmed with specifics?

- [ ] Is uncertainty communicated clearly?

- [ ] Do refusals offer helpful alternatives?

- [ ] Can users easily correct or adjust?

- [ ] Is there always a path forward?

**Remember:** You're designing the **relationship** between people and AI. Make it feel like a helpful collaboration, not a black box.

---

flowchart TD

    A[🎯 User Makes a Request] --> B{What Kind of Request?}

    

    B --> C[Asks a Question]

    B --> D[Takes an Action]

    B --> E[Requests Something Complex]

    B --> F[Requests Something Unsafe]

    

    C --> G[🟢 ANSWER CLEARLY<br>Show answer with sources]

    D --> H[🟡 CONFIRM IMPACT<br>Show who's affected]

    E --> I[🟠 BE HONEST<br>Show uncertainty]

    F --> J[🔴 REFUSE GRACEFULLY<br>Offer alternatives]

    

    G --> K[User Can Trust the Info]

    H --> K

    I --> K

    J --> K

    

    K --> L{Always Provide These Controls}

    

    L --> M[🛡️ Safety Tools]

    L --> N[🔍 Trust Tools]

    L --> O[🎯 Intent Tools]

