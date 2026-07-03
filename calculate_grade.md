def calculate_grade(scores): 
    # 1. เช็คกรณีลิสต์ว่างเพื่อป้องกัน ZeroDivisionError
    if not scores:
        return "N/A", 0

    # 2. ใช้ sum() เพื่อหาผลรวมแทนการเขียน loop (สะอาดและเร็วกว่า)
    total = sum(scores) 
    average = total / len(scores) 

    # 3. จัดย่อหน้า (Indentation) ให้ถูกต้องและตรงกัน
    if average >= 80: 
        grade = "A" 
    elif average >= 70: 
        grade = "B" 
    elif average >= 60: 
        grade = "C" 
    elif average >= 50: 
        grade = "D" 
    else: 
        grade = "F" 

    return grade, average 

# ทดสอบใช้งาน
scores = [85, 92, 78, 88, 95] 
grade, avg = calculate_grade(scores)

print(f"เกรดที่ได้: {grade}")
print(f"คะแนนเฉลี่ย: {avg:.2f}")
print(calculate_grade([]))
