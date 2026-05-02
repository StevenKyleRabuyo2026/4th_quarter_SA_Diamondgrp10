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
