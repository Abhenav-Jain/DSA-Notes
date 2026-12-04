# LeetCode 1921 — Eliminate Maximum Number of Monsters

**Difficulty:** Medium | **Pattern:** Greedy + Sorting | **Time:** O(n log n) | **Space:** O(n)

---

### 🏷️ Tags

`Array` · `Greedy` · `Sorting` · `Math` · `Simulation`

---

# ⚡ 30-Second Recap

### The Entire Problem in One Idea

**Monsters ke arrival time calculate karo, unhe ascending order mein sort karo aur har minute ek monster eliminate karte jao.**

| Step | What to do |
|---|---|
| 1. Calculate | Har monster ka arrival time = `ceil(dist[i] / speed[i])` |
| 2. Sort | Arrival times ko ascending order mein sort karo |
| 3. Shoot | Har minute ek monster eliminate karo |
| 4. Check | Agar current monster ke arrival time tak shoot karne ka time mil raha hai, toh eliminate karo |
| 5. Stop | Agar monster already city mein pahunch gaya, toh answer return karo |

### Memory Hook

**"Nearest deadline first — har minute ek monster, deadline miss hui toh game over!"**

---

# 📝 1. Problem Statement

Ek city par `n` monsters attack karne aa rahe hain.

Har monster ke paas do properties hain:

- `dist[i]` = Monster ki city se initial distance.
- `speed[i]` = Monster ki speed.

Tumhare paas ek weapon hai jo:

- Ek minute mein maximum ek monster eliminate kar sakta hai.
- Weapon ko minute 0 par bhi use kar sakte ho.
- Har monster ko eliminate karne mein exactly 1 minute lagta hai.

**Important:** Har minute ke start mein tum ek monster ko eliminate kar sakte ho, provided woh abhi city tak nahi pahuncha hai.

Agar koi monster city tak pahunch gaya, toh tum haar jaoge.

**Goal:** Maximum kitne monsters eliminate kar sakte ho?

### Example

`dist = [1, 3, 4]`

`speed = [1, 1, 1]`

Arrival times:

- Monster 0 → 1 minute
- Monster 1 → 3 minutes
- Monster 2 → 4 minutes

Timeline:

| Time | Action |
|---|---|
| 0 | Monster 0 eliminate |
| 1 | Monster 1 eliminate |
| 2 | Monster 2 eliminate |
| 3 | All monsters already eliminated |

**Answer = 3**

---

# 🧠 2. Core Intuition — Problem Ko Actually Samjho

Sabse pehle ek important observation:

Humein monsters ki distance directly compare nahi karni.

Humein ye jaan-na hai ki **kaunsa monster sabse pehle city tak pahunchne wala hai.**

Kyun?

Because weapon ek minute mein sirf ek monster eliminate kar sakta hai.

Agar koi monster bahut jaldi city tak pahunchne wala hai, toh usko priority deni padegi.

Isliye har monster ka arrival time calculate karenge.

### Step 1: Arrival Time Calculate Karo

Basic formula:

`Time = Distance / Speed`

Lekin yahan ek important twist hai.

Agar monster ko city tak pahunchne mein 2.3 minutes lagte hain, toh woh 3rd minute tak city pahunch jayega.

Isliye humein ceiling function use karna hai.

`arrival_time = ceil(dist / speed)`

Example:

| Distance | Speed | Actual Time | Arrival Time |
|---|---|---|---|
| 10 | 2 | 5.0 | 5 |
| 10 | 3 | 3.33 | 4 |
| 7 | 2 | 3.5 | 4 |
| 5 | 4 | 1.25 | 2 |
| 3 | 5 | 0.6 | 1 |

**Why Ceiling?**

Kyuki monster fractional minute mein bhi city pahunch sakta hai, aur tumhare paas shooting ka opportunity sirf integer minute ke start par hai.

For example:

Monster ko 1.2 minutes lagte hain.

- Minute 0 par shoot kar sakte ho.
- Minute 1 par bhi shoot kar sakte ho.
- Minute 2 se pehle monster city pahunch chuka hoga.

Therefore, arrival time = 2.

### Step 2: Arrival Times Sort Karo

Maan lo arrival times hain:

`time = [4, 1, 3, 2]`

Ascending sort:

`time = [1, 2, 3, 4]`

Ab humein pata hai:

- First monster sabse pehle aayega.
- Second monster uske baad.
- Third monster uske baad.
- Fourth monster sabse late aayega.

### Step 3: Ek Minute Mein Ek Monster

Ab imagine karo:

- Minute 0 → First monster shoot.
- Minute 1 → Second monster shoot.
- Minute 2 → Third monster shoot.
- Minute 3 → Fourth monster shoot.

Lekin har monster ka arrival deadline bhi hai.

Agar current time uske arrival time ke equal ya greater ho gaya, toh monster already city pahunch chuka hai.

Isliye condition:

`if (time[i] <= current_time)`

Then game over!

Otherwise, eliminate the monster.

---

# 🔬 3. The Most Important Concept — Arrival Time as Deadline

Is problem ko samajhne ka best tareeka hai:

**Har monster ki ek deadline hai.**

Arrival time = Deadline.

Tumhare paas har minute sirf ek monster eliminate karne ka capacity hai.

Therefore:

- Sabse pehle aane wale monster ko pehle eliminate karo.
- Baad mein aane wale monsters ko baad mein eliminate karo.

Ye exactly Earliest Deadline First (EDF) scheduling jaisa greedy idea hai.

### Example

`dist = [4, 3, 2]`

`speed = [1, 1, 1]`

Arrival times:

`[4, 3, 2]`

Sorted:

`[2, 3, 4]`

Ab:

| Monster | Arrival Deadline | Shooting Time | Can Eliminate? |
|---|---:|---:|---|
| M1 | 2 | 0 | Yes |
| M2 | 3 | 1 | Yes |
| M3 | 4 | 2 | Yes |

Total = 3 monsters.

Notice:

Humne distance ke according sorting nahi ki.

Humne arrival time ke according sorting ki.

**Because distance alone doesn't determine which monster arrives first. Speed bhi equally important hai.**

---

# 💻 4. Your C++ Solution

    class Solution {
    public:
        int eliminateMaximum(vector<int>& dist, vector<int>& speed) {
            int n = dist.size();
            vector<int> time(n);

            for (int i = 0; i < n; i++) {
                time[i] = ceil((double)dist[i] / speed[i]);
            }

            sort(time.begin(), time.end());

            int count = 1;
            int time_passed = 1;

            for (int i = 1; i < n; i++) {
                if (time[i] - time_passed <= 0) {
                    return count;
                }

                count++;
                time_passed++;
            }

            return count;
        }
    };

---

# 🔍 5. Code Understanding — Line by Line

### Step 1: Number of Monsters

    int n = dist.size();

Total monsters ki count store kar rahe hain.

### Step 2: Arrival Time Array

    vector<int> time(n);

Ek separate vector create kiya jisme har monster ka city tak pahunchne ka time store hoga.

### Step 3: Calculate Arrival Time

    for (int i = 0; i < n; i++) {
        time[i] = ceil((double)dist[i] / speed[i]);
    }

Yahan teen important cheezein hain:

1. `dist[i] / speed[i]` → Travel time calculate karta hai.
2. `(double)` → Floating-point division ensure karta hai.
3. `ceil()` → Next integer tak round up karta hai.

Example:

`dist[i] = 7`

`speed[i] = 2`

Actual time = 3.5

Arrival time = 4

Isliye `time[i] = 4`.

### Step 4: Sort Arrival Times

    sort(time.begin(), time.end());

Ascending order mein sort kar rahe hain.

Why?

Humein earliest arrival wale monster ko pehle eliminate karna hai.

### Step 5: Initialize Variables

    int count = 1;
    int time_passed = 1;

Yahan thoda dhyan dena.

Hum minute 0 par first monster eliminate kar sakte hain.

Isliye first monster ko already eliminated assume kar rahe hain.

- `count = 1` → First monster eliminated.
- `time_passed = 1` → Ab next monster ko eliminate karne ka time minute 1 hai.

**Why can we always eliminate the first monster?**

Because constraints mein `dist[i] >= 1` aur `speed[i] >= 1` hain.

Isliye minimum arrival time 1 minute hai.

Minute 0 par first monster definitely city nahi pahuncha hoga.

### Step 6: Iterate Over Remaining Monsters

    for (int i = 1; i < n; i++)

First monster already eliminate kar chuke hain.

Ab second monster se iteration start karenge.

### Step 7: Check Deadline

    if (time[i] - time_passed <= 0) {
        return count;
    }

Ye poore solution ki most important condition hai.

Iska meaning:

`time[i] <= time_passed`

Agar monster ka arrival time current shooting time ke equal ya usse kam hai, toh monster city pahunch chuka hai.

Hum usko eliminate nahi kar sakte.

Therefore, current count return kar do.

### Step 8: Successful Elimination

    count++;
    time_passed++;

Agar monster time par nahi pahuncha:

- Ek aur monster eliminate ho gaya.
- Ek minute pass ho gaya.

Dono variables increment kar do.

### Step 9: Return Answer

    return count;

Agar saare monsters eliminate ho gaye, toh total count return kar do.

---

# 🔥 6. Detailed Dry Run

**Input:**

`dist = [1, 3, 4, 7, 9]`

`speed = [1, 1, 1, 2, 3]`

### Step 1: Calculate Arrival Times

| Monster | Distance | Speed | Arrival Time |
|---|---:|---:|---:|
| M0 | 1 | 1 | 1 |
| M1 | 3 | 1 | 3 |
| M2 | 4 | 1 | 4 |
| M3 | 7 | 2 | 4 |
| M4 | 9 | 3 | 3 |

Arrival time:

`[1, 3, 4, 4, 3]`

### Step 2: Sort

`[1, 3, 3, 4, 4]`

### Step 3: Simulation

Initial:

`count = 1`

`time_passed = 1`

| i | Arrival Time | Current Time | Condition | Action |
|---|---:|---:|---|---|
| 0 | 1 | 0 | First monster | Eliminate |
| 1 | 3 | 1 | 3 > 1 | Eliminate |
| 2 | 3 | 2 | 3 > 2 | Eliminate |
| 3 | 4 | 3 | 4 > 3 | Eliminate |
| 4 | 4 | 4 | 4 <= 4 | Cannot eliminate |

At `i = 4`:

`time[4] - time_passed = 4 - 4 = 0`

Condition true.

Return `count = 4`.

**Final Answer = 4** ✅

---

# ⚖️ 7. Why Greedy Works — Exchange Argument

Ab ek important question:

**Hum ascending order mein sort karke earliest arrival wale monster ko pehle kyun eliminate karte hain?**

Maan lo do monsters hain:

- Monster A arrives at time 2.
- Monster B arrives at time 5.

Suppose hum B ko pehle eliminate karte hain aur A ko baad mein.

Schedule:

- Minute 0 → B
- Minute 1 → A

Lekin A ka deadline 2 hai, aur B ka deadline 5 hai.

Humne unnecessarily B ko priority de di.

Agar order swap kar dein:

- Minute 0 → A
- Minute 1 → B

Dono eliminate ho jaate hain.

Aur koi deadline violate nahi hoti.

### General Proof

Maan lo:

- Monster A ki deadline = `dA`
- Monster B ki deadline = `dB`
- `dA < dB`

Agar B ko A se pehle shoot kar rahe hain:

- B gets time `t`.
- A gets time `t + 1`.

Swap karne par:

- A gets time `t`.
- B gets time `t + 1`.

Since `dA < dB`:

Agar original schedule mein A deadline meet kar raha tha, toh usse pehle shoot karne par definitely deadline meet karega.

B ko ek minute baad shoot karne se bhi uski deadline meet hogi, because:

`dB > dA`

Therefore, swapping the two monsters does not make the schedule worse.

Repeatedly swapping such inversions gives ascending deadline order.

**Conclusion:** Earliest arrival time first is an optimal greedy strategy.

---

# 🚫 8. Common Wrong Approaches

### Mistake 1: Directly Sort by Distance

Wrong idea:

`sort(dist.begin(), dist.end())`

Problem:

Distance alone doesn't determine arrival time.

Example:

| Monster | Distance | Speed | Arrival |
|---|---:|---:|---:|
| A | 10 | 10 | 1 |
| B | 5 | 1 | 5 |

Monster B is closer, but Monster A arrives first.

Therefore, sort by arrival time, not distance.

### Mistake 2: Sort by Speed

Wrong idea:

Fastest monster first.

Problem:

Speed alone is also insufficient.

A very fast monster can still be far away.

Always calculate:

`ceil(dist / speed)`

### Mistake 3: Use Floor Instead of Ceiling

Wrong:

`dist[i] / speed[i]`

Integer division floor kar degi.

Example:

`7 / 2 = 3`

But actual arrival time is 4.

Correct:

`ceil(7.0 / 2) = 4`

### Mistake 4: Start Shooting at Minute 1

Wrong assumption:

First monster ko minute 1 par eliminate karenge.

Actually, weapon minute 0 par bhi use ho sakta hai.

Therefore, first monster is eliminated at minute 0.

---

# 🚀 9. Optimized C++ Implementation

Tera existing solution logically correct hai.

Lekin `ceil()` aur floating-point division avoid kar sakte hain.

Integer ceiling formula:

`ceil(a / b) = (a + b - 1) / b`

Since `a` and `b` are positive integers.

### Optimized Code

    class Solution {
    public:
        int eliminateMaximum(vector<int>& dist, vector<int>& speed) {
            int n = dist.size();
            vector<int> time(n);

            // Calculate integer arrival times
            for (int i = 0; i < n; i++) {
                time[i] = (dist[i] + speed[i] - 1) / speed[i];
            }

            // Earliest arrival first
            sort(time.begin(), time.end());

            // Shoot one monster at minute 0, 1, 2...
            for (int i = 0; i < n; i++) {
                if (time[i] <= i) {
                    return i;
                }
            }

            return n;
        }
    };

### Why Is This Cleaner?

Notice:

Your code:

- `count = 1`
- `time_passed = 1`
- Loop starts from `i = 1`.

Optimized code:

- `i = 0` se start.
- Current shooting time directly `i` hai.
- Agar `time[i] <= i`, toh `i` monsters eliminate ho chuke hain.

Therefore, separate `count` aur `time_passed` variables ki zaroorat nahi.

**Important:** Dono implementations ka logic same hai.

---

# ⏱️ 10. Complexity Analysis

Let `n = dist.size()`.

| Operation | Time Complexity |
|---|---|
| Calculate Arrival Times | O(n) |
| Sort Arrival Times | O(n log n) |
| Simulate Elimination | O(n) |
| Total | O(n log n) |

**Space Complexity:**

- Arrival time vector = O(n)
- Sorting stack = O(log n)

Total auxiliary space = O(n).

### Final Complexity

| Complexity | Value |
|---|---|
| Time | O(n log n) |
| Space | O(n) |

---

# 🧪 11. Important Edge Cases

### Case 1: Only One Monster

`dist = [3]`

`speed = [1]`

Arrival = `[3]`

Minute 0 → Eliminate.

Answer = 1.

### Case 2: All Monsters Arrive at Same Time

`dist = [1, 2, 3]`

`speed = [1, 2, 3]`

Arrival = `[1, 1, 1]`

Minute 0 → First monster eliminated.

Minute 1 → Second monster has already arrived.

Answer = 1.

### Case 3: Very Fast Monster

`dist = [100, 1, 50]`

`speed = [1, 100, 1]`

Arrival = `[100, 1, 50]`

Sorted = `[1, 50, 100]`

Minute 0 → Eliminate first.

Minute 1 → Eliminate second.

Minute 2 → Eliminate third.

Answer = 3.

### Case 4: All Monsters Can Be Eliminated

`dist = [10, 20, 30]`

`speed = [1, 1, 1]`

Arrival = `[10, 20, 30]`

Sorted = `[10, 20, 30]`

All deadlines are met.

Answer = 3.

### Case 5: Immediate Deadline Conflict

`dist = [1, 1, 2]`

`speed = [1, 1, 1]`

Arrival = `[1, 1, 2]`

Minute 0 → First monster eliminated.

Minute 1 → Second monster already arrived.

Answer = 1.

---

# 🔗 12. Related Problems

| Problem | Concept |
|---|---|
| 1921. Eliminate Maximum Number of Monsters | Greedy + Sorting + Deadlines |
| 1029. Two City Scheduling | Greedy + Difference Sorting |
| 621. Task Scheduler | Greedy + Frequency |
| 1834. Single-Threaded CPU | Sorting + Priority Queue |
| 253. Meeting Rooms II | Sorting + Heap |
| 630. Course Schedule III | Greedy + Priority Queue |

**Important Connection:**

LeetCode 1921 and LeetCode 1834 both involve scheduling tasks according to time-related constraints.

LeetCode 1921 uses Earliest Deadline First.

LeetCode 1834 uses task availability time and processing time with a priority queue.

---

# 📋 13. Tracker Entry

| Column | Entry |
|---|---|
| Greedy Choice | Eliminate monster with earliest arrival time |
| Sorting | Ascending arrival time |
| Formula | `ceil(dist[i] / speed[i])` |
| Deadline Check | `time[i] <= i` |
| Wrong Greedy | Sorting directly by distance or speed |
| Proof | Exchange Argument |
| Pattern | Greedy + Sorting + Deadline Scheduling |

---

# 🎯 14. Interview Talking Points

If interviewer asks you to explain the solution:

1. "First, I calculate the arrival time of every monster using ceil(distance / speed)."

2. "Since I can eliminate only one monster per minute, I need to prioritize monsters that arrive earliest."

3. "Therefore, I sort all arrival times in ascending order."

4. "I start shooting at minute 0. For the monster at sorted index i, its scheduled elimination time is also i."

5. "If its arrival time is less than or equal to i, it has already reached the city, so I return i."

6. "Otherwise, I continue. If every monster is eliminated, I return n."

**Time Complexity:** O(n log n)

**Space Complexity:** O(n)

---

# 🧠 15. Final Revision Checklist

- [ ] Understand why arrival time matters more than distance.
- [ ] Understand why we use ceiling.
- [ ] Understand why sorting is ascending.
- [ ] Understand why first monster is eliminated at minute 0.
- [ ] Understand why `time[i] <= i` means failure.
- [ ] Understand the exchange argument.
- [ ] Can write the optimized C++ solution independently.
- [ ] Can explain the solution in an interview.

---

# 🏆 FINAL MEMORY HOOK

**"Calculate Deadlines → Sort Earliest First → Shoot at Minute i → If Deadline <= i, GAME OVER!"**

### The Entire Greedy Logic in One Line:

`Sort(arrivalTimes.begin(), arrivalTimes.end());`

`if (arrivalTimes[i] <= i) return i;`

`return n;`

**Pattern to remember:**

Whenever you have multiple entities with deadlines and limited processing capacity, think about sorting by the earliest deadline first.

---
