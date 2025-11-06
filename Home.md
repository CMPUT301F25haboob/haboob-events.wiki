# 🌪️ Welcome to the **Haboob-Events Wiki**

This is where we store the **storyboards** and **CRC (Class-Responsibility-Collaborator)** diagrams for **Project 1**.

---

## 🧭 Terminology & Flow Overview

### General Entrant Flow

1. **User joins the `waitList`.**

   > **waitList** — The list of entrants waiting for the lottery to occur.

2. 🎲 **Lottery happens!**

---

### ✅ If the entrant *was selected*:

- ➕ Added to the **`inviteList`**  
- 📢 Entrant is notified and can **accept** or **cancel** the invitation  
  > _Note: the `inviteList` should be capped at event capacity._  
- ❌ Removed from **`waitList`** upon invitation  
- 🟢 On **acceptance**, moved to **`enrolledList`**  
- 🔴 On **cancellation**, moved to **`cancelledList`**

> 💡 **If someone cancels from the invite list:**  
> Another entrant from the **`waitList`** is invited to join the **`inviteList`**.

---

### 🚫 If the entrant *was not selected*:

- Remains in the **`waitList`** for future lotteries.

---

**Last updated:** _November 2025_  
**Maintainers:** Team Haboob Events 🌪️
