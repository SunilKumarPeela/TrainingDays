## 🏋️ Training Days

Generates a random athletic event and calculates how many **training days** are required, then prints a friendly message to the console.

---

### 💻 Code
```javascript
// Training Days — Codecademy-style solution (clean & bug-free)

// Randomly choose an event for an athlete
const getRandEvent = () => {
  const events = ['Marathon', 'Triathlon', 'Pentathlon'];
  const idx = Math.floor(Math.random() * events.length);
  return events[idx];
};

// Map each event to recommended training days
const getTrainingDays = (event) => {
  switch (event) {
    case 'Marathon':
      return 50;
    case 'Triathlon':
      return 100;
    case 'Pentathlon':
      return 200;
    default:
      throw new Error(`Unknown event: ${event}`);
  }
};

// Build a message about the athlete's event
const getEventMessage = (name, event) =>
  `${name} is competing in a ${event}!`;

// Build a message about training time
const getTrainingMessage = (name, days) =>
  `${name} needs to train for ${days} days.`;

// ----- Demo: change the names to test -----
const athlete1 = 'Sunil';
const athlete2 = 'Ava';

const event1 = getRandEvent();
const days1 = getTrainingDays(event1);

const event2 = getRandEvent();
const days2 = getTrainingDays(event2);

// Output
console.log(getEventMessage(athlete1, event1));
console.log(getTrainingMessage(athlete1, days1));
console.log('---');
console.log(getEventMessage(athlete2, event2));
console.log(getTrainingMessage(athlete2, days2));
```

---

### 📦 Example Output
```
Sunil is competing in a Marathon!
Sunil needs to train for 50 days.
---
Ava is competing in a Pentathlon!
Ava needs to train for 200 days.
```

---

### 🎯 Skills Learned
- Pure functions and return values
- Random selection with `Math.random()`
- `switch` mapping for configuration
- String templating with template literals
