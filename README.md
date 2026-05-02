# ===============================
# PSHS GRADE CALCULATOR
# ===============================

print("=== PSHS GRADE CALCULATOR ===")

# Convert percentage to point grade
def percent_to_point(p):
    brackets = [
        (96, 1.00), (90, 1.25), (84, 1.50), (78, 1.75),
        (72, 2.00), (66, 2.25), (60, 2.50), (55, 2.75),
        (50, 3.00), (40, 4.00), (0, 5.00)
    ]
    for cutoff, grade in brackets:
        if p >= cutoff:
            return grade

# Adjectival equivalent
def adjectival(grade):
    labels = [
        (1.00, "EXCELLENT"),
        (1.50, "VERY GOOD"),
        (2.00, "GOOD"),
        (2.50, "SATISFACTORY"),
        (3.00, "FAIR"),
        (4.00, "FAILED ON CONDITION"),
        (5.00, "FAILED")
    ]
    for limit, label in labels:
        if grade <= limit:
            return label
        
def get_percent(prompt):
    while True:
        try:
            val = float(input(prompt))
            if 0 <= val <= 100:
                return val
            print("Must be 0–100.")
        except:
            print("Invalid input.")

# Compute Tentative Quarter Grade
def compute_TQ(fas, sas, exam):
    fa_avg = sum(fas) / len(fas)
    sa_avg = (sum(sas) + exam) / (len(sas) + 1)
    return 0.30 * fa_avg + 0.70 * sa_avg

# Input a quarter
def input_quarter(q_num):
    print(f"\n=== Quarter {q_num} ===")

    fas = [percent_to_point(get_percent(f"FA{i+1}: ")) for i in range(3)]
    sas = [percent_to_point(get_percent(f"SA{i+1}: ")) for i in range(2)]
    exam = percent_to_point(get_percent("Exam: "))

    return compute_TQ(fas, sas, exam)

# Compute weighted rolling grades
def compute_final_grades(tqs):
    q_grades = [tqs[0]]
    for i in range(1, 4):
        new_q = (q_grades[i-1] + 2 * tqs[i]) / 3
        q_grades.append(new_q)
    return q_grades
# ===============================
# MAIN PROGRAM
# ===============================

print("Enter all grades as PERCENT values (0-100).")

# Collect all quarters 
tqs = [input_quarter(i+1) for i in range(4)]

# Compute final grades
q1, q2, q3, q4 = compute_final_grades(tqs)

# ===============================
# OUTPUT
# ===============================
print("\n====== RESULTS ======")
for i, q in enumerate([q1, q2, q3, q4], start=1):
    print(f"Q{i}: {q:.2f}")

print(f"\nFinal Grade: {q4:.2f}")
print(f"Adjectival Equivalent: {adjectival(q4)}")
