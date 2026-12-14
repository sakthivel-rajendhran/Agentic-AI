# Agentic-AI
# Day 1
# AGENTIC AI – PRE-ASSESSMENT
## Build Your First AI Agent
**DMI College of Engineering – Final Year Students**

**Student Name:** Sakthivel R  
**Department / Year:** CSE / IV Year  
**Date:** 14 December 2026  
**Duration:** 60–90 Minutes

---

## 1. Assessment Overview

**Objective:** To understand AI agents, learn basic Python programming, solve problems and build a simple Student Assistant.

**Scenario:** A college needs a Student Assistant that can answer common questions about college timings, assignments, examinations, courses and placements.

## 2. Step 1 – Understand AI Agents

**1. What is Artificial Intelligence?**

Artificial Intelligence is a technology that allows computers or machines to think, learn and perform tasks like humans.

**2. What is an AI agent?**

An AI agent is a system that understands a task, makes decisions and performs actions to achieve a goal.

**3. What is the difference between a chatbot and an AI agent?**

- Chatbot: Mainly answers questions and communicates with users.
- AI Agent: Understands tasks, makes decisions and takes actions to complete them.

**4. What does autonomous decision-making mean?**

It means a system can make its own decisions and perform tasks without needing human instructions at every step.

---

## 3. Step 2 – Identify the Agent Components

- **Goal:** Help students with common college-related questions.
- **Input:** Questions entered by students.
- **Brain / Logic:** Python conditions that identify questions and select answers.
- **Tools:** Python functions and built-in programming features.
- **Output:** Answers displayed to students.

---

## 4. Step 3 – Development Environment

Tools used:

- Python 3.11 or later
- Visual Studio Code
- Python Extension
- Python source file: `student_agent.py`

---

## 5. Step 4 – Python Student Assistant Program

```python
def student_agent(question):
    question = question.lower()

    if "timing" in question:
        return "College timing is 9 AM to 4 PM."

    elif "assignment" in question:
        return "Please check your subject assignment deadline."

    elif "placement" in question:
        return "Start preparing aptitude, Python and communication skills."

    elif "exam" in question:
        return "Prepare unit-wise notes and practise previous questions."

    # NEW FEATURE 1: Attendance Information
    elif "attendance" in question:
        return "Please maintain at least 75% attendance."

    # NEW FEATURE 2: Library Information
    elif "library" in question:
        return "College library is open from 9 AM to 5 PM."

    else:
        return "Sorry, I need more information."


print("AI STUDENT ASSISTANT")

while True:
    user_input = input("\nAsk your question: ")

    if user_input.lower() == "exit":
        print("Thank you!")
        break

    response = student_agent(user_input)
    print("Agent:", response)
```

---

## 6. Step 5 – Program Testing

| Input Question | Expected Response |
|---|---|
| What are the college timings? | College timing is 9 AM to 4 PM. |
| How can I prepare for placements? | Start preparing aptitude, Python and communication skills. |
| When should I complete my assignment? | Please check your subject assignment deadline. |
| How can I prepare for exams? | Prepare unit-wise notes and practise previous questions. |
| What is the attendance requirement? | Please maintain at least 75% attendance. |
| What is the library timing? | College library is open from 9 AM to 5 PM. |

**To stop the program:** Type `exit`.

---

## 7. Step 6 – Student Extension Task

### Feature 1: Attendance Information

Added an attendance feature to provide students with the minimum attendance requirement of 75%.

### Feature 2: Library Information

Added a library feature to provide students with the college library opening and closing times (9 AM to 5 PM).

---

## 8. Step 7 – Reflect on Agent Behaviour

**1. Can this program independently plan a sequence of actions?**

No, it only checks keywords and provides predefined answers.

**2. Can it call external tools or APIs?**

No, the current program does not use external tools or APIs.

**3. Does it remember previous conversations?**

No, it does not store or remember previous conversations.

**4. What additional features would make it more autonomous?**

Adding AI models, memory, external tools and automatic decision-making would make it more autonomous.

---

## 9. Knowledge Check – Multiple-Choice Questions

**1. What is the main purpose of an AI agent?**

**Answer: B.** Work toward a goal by observing, deciding and acting.

**2. Which component helps an agent perform an external task?**

**Answer: A.** Tool.

**3. What is the role of memory in an AI agent?**

**Answer: B.** Retain relevant previous information.

**4. Which programming language is used in this practical?**

**Answer: C.** Python.

**5. What can distinguish an AI agent from a basic rule-based chatbot?**

**Answer: A.** It can plan and take actions using tools.

---

## 10. Program Explanation (8 Lines)

1. First, I created a function called `student_agent()` to receive student questions.
2. I converted the questions into lowercase using `lower()`.
3. I used `if-elif` conditions to check the student's questions.
4. Based on the question, the program gives suitable answers.
5. I added an attendance feature to provide attendance information.
6. I added a library feature to provide library timings.
7. I used a `while` loop to keep the program running until the user types `exit`.
8. Finally, the program displays the answer using `print()`.

---

## 11. Student Reflection

**1. What was the most challenging part of this task?**

The most challenging part was writing the correct conditions to identify student questions and provide suitable answers.

**2. What feature would you add next, and why?**

I would add a timetable feature to help students easily check their daily class schedules.

**3. What is one real-world problem that could be solved using an AI agent?**

An AI agent can help students by automatically answering college-related questions and providing important academic information.

---

## 12. Final Submission Checklist

- [x] Python and VS Code setup.
- [x] Python source code (`student_agent.py`).
- [x] Student Assistant program.
- [x] Two additional features.
- [x] Knowledge-check answers.
- [x] Program explanation (8 lines).
- [x] Student reflection.

---

## 13. Conclusion

Through this practical, I learned the basics of AI agents and Python programming. I created a simple Student Assistant that answers college-related questions and added two new features for attendance and library information. This task helped me understand how basic AI agent logic works.

**Project:** Build Your First AI Agent  
**Institution:** DMI College of Engineering
