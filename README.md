# 🖥️ CPU Scheduling Simulator

A web-based **CPU Scheduling Simulator** built using **HTML, CSS, and JavaScript** that demonstrates and compares the performance of multiple CPU scheduling algorithms. Simply enter the process information, and the simulator calculates the scheduling metrics for every algorithm, recommends the best-performing one, and visualizes the execution using Gantt Charts.

## ✨ Features

- 📥 Add or remove processes dynamically
- ⏱️ Enter **Arrival Time**, **Burst Time**, and **Priority** for each process
- 🔄 Input **Time Quantum** for Round Robin scheduling
- ⚡ Simulates multiple CPU scheduling algorithms:
  - First Come First Serve (FCFS)
  - Shortest Job First (SJF)
  - Shortest Remaining Time First (SRTF)
  - Priority Scheduling (Non-Preemptive)
  - Priority Scheduling (Preemptive)
  - Round Robin (RR)
- 📊 Calculates:
  - Average Waiting Time (AWT)
  - Average Turnaround Time (ATAT)
- 🏆 Automatically identifies the **best scheduling algorithm** based on the lowest Average Turnaround Time.
- 📈 View the results of every scheduling algorithm.
- 📅 Generate and view the **Gantt Chart** for each algorithm.
- 🔄 Reset all inputs and results with a single click.

---

## 🛠️ Technologies Used

- HTML5
- CSS3
- JavaScript (Vanilla JS)

---

## 🚀 Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/arsaimon00/cpu-scheduling-simulator.git
```

### 2. Open the Project

Simply open the **`index.html`** file in your preferred web browser.

No installation or additional dependencies are required.

---

## 📖 How to Use

### Step 1
Open **`index.html`** in your browser.

### Step 2
Use the **Add Process** button to create new process rows.

If needed, click **Remove Process** to decrease the number of processes.

### Step 3
For each process, enter:

- Arrival Time
- Burst Time
- Priority

### Step 4
Enter the **Time Quantum** value for the Round Robin algorithm.

### Step 5
Click **Show**.

The simulator will:

- Execute all supported scheduling algorithms
- Calculate Average Waiting Time and Average Turnaround Time
- Display the results for every algorithm
- Recommend the best-performing scheduling algorithm

### Step 6
Click the **GC** button beside any algorithm to display its Gantt Chart.

### Step 7
Click **Reset** to clear all inputs and results.

---

## 📊 Supported Algorithms

| Algorithm | Supported |
|-----------|-----------|
| First Come First Serve (FCFS) | ✅ |
| Shortest Job First (SJF) | ✅ |
| Shortest Remaining Time First (SRTF) | ✅ |
| Priority Scheduling (Non-Preemptive) | ✅ |
| Priority Scheduling (Preemptive) | ✅ |
| Round Robin (RR) | ✅ |

---

## 📌 Performance Metrics

The simulator computes:

- Average Waiting Time (AWT)
- Average Turnaround Time (ATAT)
- Best Scheduling Algorithm
- Gantt Chart for each algorithm

---

## 🎯 Purpose

This project was developed as an educational tool to help students understand and compare various CPU scheduling algorithms used in Operating Systems. By providing interactive inputs, detailed performance metrics, and Gantt Chart visualization, users can easily analyze the behavior and efficiency of different scheduling techniques.

---

## 📄 License

This project is intended for educational and learning purposes.
