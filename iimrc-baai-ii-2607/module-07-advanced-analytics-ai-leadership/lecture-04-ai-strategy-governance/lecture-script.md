# Lecture Script: AI Strategy, Governance & Leadership

### Agenda

| Topic | Description | Time |
| :--- | :--- | :--- |
| **1** | AI Strategy: Why We Build | 25 MIN |
| **2** | AI Governance: The Rules We Follow | 25 MIN |
| **3** | Leadership: Guiding the Team | 25 MIN |
| **4** | Innovation & Advantage: Winning the Market | 30 MIN |
| — | Closing: Outcome & Summary | 15 MIN |

**Total: 120 MIN**

---

### Scenario: Zomato’s Crossroads

**[Instructor Action: Start with an Opening Poll 🎯]**
*Instructor asks the chat:* "If you were the CEO of Zomato, what is your biggest fear with AI? A) It predicts the wrong delivery time. B) It shares user data by mistake. C) It is too expensive to build."

**Instructor:** Imagine you lead Zomato. You are the market leader. Your delivery riders use AI to find the fastest route. Your app uses AI to guess what food you want. But last month, your customer support AI made a huge mistake. It accidentally sent a customer's private phone number to a restaurant. People are angry on social media. Your competitor, Swiggy, is watching and waiting to steal your users. 

### Problem Statement

How do you use AI to keep your competitive edge and grow your business, without breaking customer trust? How do you set rules for the AI, and how do you lead your team to follow them?

### What We Will Use
*   **Python (Pandas)**: To look at a dataset of AI incidents.
*   **Python (Matplotlib)**: To draw a simple chart showing which problems cost us the most.

### How (The Strategy Flow)

```mermaid
graph TD
    A[AI Strategy: What is our goal?] --> B(AI Governance: What are the rules?)
    B --> C(Leadership: How do we train the team?)
    C --> D(Innovation: How do we beat Swiggy?)
    style A fill:#f9f,stroke:#333,stroke-width:2px
    style B fill:#bbf,stroke:#333,stroke-width:2px
    style C fill:#bfb,stroke:#333,stroke-width:2px
    style D fill:#fbf,stroke:#333,stroke-width:2px
```

---

### Topic 1: AI Strategy: Why We Build

**Bridge Question:** Why are we spending money on AI in the first place? Is it just because it is new?

**Example:** 
Think of AI like a new delivery bike. You do not buy the bike just to park it in the garage. You buy it to deliver food faster and make more money. A good strategy means you only build AI that solves a clear business problem. For Zomato, a good strategy is: "Use AI to cut delivery time by 5 minutes." A bad strategy is: "Use AI for everything."

**Extending it:** 
When you build an AI strategy, you must look at your business goals first. Then you ask, "Can AI help us get there?" If the answer is no, you do not use AI. Strategy is about saying "no" to bad ideas so you can focus on the winners.

**Quiz:**
*Instructor asks the chat:* "Which of these is a bad AI Strategy?"
A) Using AI to predict how many riders we need on Friday night.
B) Using AI to write funny jokes in the app.
C) Using AI to find the fastest route.
*(Answer: B. It does not solve a core business problem.)*

---

### Topic 2: AI Governance: The Rules We Follow

**Bridge Question:** We have a plan, but who makes sure the AI behaves? 

**Example:** 
Let's look at our dataset. We have a file called `zomato_ai_incidents.csv` in our `data/` folder. It has 120 rows of real-looking incidents. Let's load it using Python and look at the first 10 rows.

**[Instructor Action: Run Python Code]**

```python
import pandas as pd

# Load the dataset
df = pd.read_csv('data/zomato_ai_incidents.csv')
print(df.head(10))
```
*Note: The dataset contains edge cases: duplicates, missing values in 'Resolution_Time_Hours', and mixed text casing in 'Issue_Type' like 'Data Leak', 'data leak', 'PRIVACY'.*

**Instructor:** Governance is like traffic rules. Without traffic lights, everyone crashes. We need rules for our AI. If the AI cannot decide, it must ask a human. If the AI needs private data, it must ask permission first. 

**Extending it:** 
Good governance means setting strict access controls. We must tell our AI: "You are not allowed to read phone numbers." We must also test our AI every month. Let's clean our data and see what the biggest issue is.

**[Instructor Action: Run Python Code]**

```python
# Clean the text and drop missing values for this quick view
df['Issue_Type'] = df['Issue_Type'].str.lower().str.strip()
df_clean = df.dropna(subset=['Resolution_Time_Hours'])

# Count the issues and plot
issue_counts = df_clean['Issue_Type'].value_counts()
issue_counts.plot(kind='bar', title='AI Incidents by Type')
```

<p align="center"><img src="images/01_incident_bar_chart.png" alt="Bar chart showing AI incident types" width="900"></p>

**Instructor:** Looking at this chart, we see 'data leak' is a huge problem. Without governance, this keeps happening. 

**Quiz:**
*Instructor asks the chat:* "A user asks the AI for another customer's address. The AI gives it. What failed?"
A) Leadership
B) Innovation
C) Governance
*(Answer: C. Governance rules should have blocked this.)*

---

### Topic 3: Leadership: Guiding the Team

**Bridge Question:** We have rules, but how do we make sure our human team follows them? 

**Example:** 
Imagine you tell your delivery riders they must use a new AI route app. They are scared. They think the app will track their breaks and get them fired. If they refuse to use it, your strategy fails. Leadership is about communication. A good leader explains *why* the app helps the rider earn more money and take safer routes.

**Extending it:** 
When an AI makes a mistake, like the phone number leak, a weak leader blames the computer. A strong leader stands up, takes responsibility, and explains how they will fix the rules. Leaders must build trust with their staff so the staff can build trust with the customers.

**Quiz:**
*Instructor asks the chat:* "The AI makes a terrible mistake. The CEO blames the software engineers in public. Is this good leadership?"
A) Yes, it shows who is at fault.
B) No, it destroys team trust.
*(Answer: B.)*

---

### Topic 4: Innovation & Competitive Advantage

**Bridge Question:** We are safe, our team is happy. But how do we beat Swiggy?

**Example:** 
To beat Swiggy, you cannot just copy them. You must innovate. Innovation means using AI in a new way. For example, Zomato could use AI to look at weather data and traffic. If it is raining heavily, the AI automatically tells the customer, "Your food might take 10 minutes longer, here is a 10% discount." Swiggy might not do this yet. That is your competitive advantage.

**Extending it:** 
Competitive advantage means having something your rivals cannot easily copy. You build this advantage by collecting unique data and training your AI better. But remember, you can only innovate fast if your Governance (rules) and Leadership (people) are already strong. If you innovate too fast without rules, you crash.

**Quiz:**
*Instructor asks the chat:* "What is a true competitive advantage?"
A) Having the cheapest prices for one day.
B) Using AI to predict exactly what a customer wants before they even open the app.
*(Answer: B.)*

---

### Closing: Outcome & Summary

**[Instructor Action: Reveal the Opening Poll 🎯]**
*Instructor:* At the start, I asked what your biggest fear was. Most of you picked B: sharing data by mistake. This proves that Governance is just as important as the AI itself. 

**Outcome Comparison Table:**

| Before this session | After this session |
| :--- | :--- |
| You thought AI was just about writing code. | You know AI requires a clear business strategy. |
| You ignored data privacy. | You know governance sets the safety rules. |
| You thought AI is a solo project. | You know leadership guides the team through change. |

**Therefore,**
A strong AI system is not just built by engineers. It is built by leaders who set a clear strategy, enforce strict governance, guide their team, and constantly innovate to stay ahead.

**Summary Table:**

| Topic | Practical value |
| :--- | :--- |
| AI Strategy | Focuses resources on business problems that actually make money. |
| AI Governance | Protects the company from legal trouble and loss of customer trust. |
| Leadership | Ensures human staff adopt AI tools successfully. |
| Innovation | Keeps the company ahead of competitors like Swiggy. |

### Announcements
*Instructor Note: Check with the Program Coordinator for any specific batch announcements this week.*

# <font color='red'>Launch the Feedback Poll</font>
**[Reminder instructor note: Copy the feedback poll link into the chat now and ask learners to fill it out before leaving.]**
