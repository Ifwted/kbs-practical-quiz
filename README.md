# Mini Rule-Based KBS: Campus Access & Safety

## Student Details
Name: Ted Mbatia  
Reg Number: 671185

---

## Project Description
This project implements a mini rule-based Knowledge-Based System (KBS) using forward chaining. The system determines whether a student is allowed campus entry based on safety and verification requirements.

The knowledge base stores facts and applies logical rules to infer new information and reach a final access decision.

---

## How to Run
1. Open `kbs_quiz.ipynb`
2. Run all cells
3. View the inferred facts and final decision

---

## Base Facts Used
- has student id
- is registered
- fees cleared
- wearing mask

---

## Rules (IF–THEN)

1. IF has_student_id THEN identity_verified  
2. IF wearing_mask THEN follows_health_rules  
3. IF identity_verified AND is_registered THEN student_verified  
4. IF student_verified AND fees_cleared THEN financially_cleared  
5. IF financially_cleared AND follows_health_rules THEN entry_granted  

---

## Final Decision Logic
Campus entry is granted if the fact **entry_granted** is inferred.

If this fact is not inferred, entry is denied.

---

## Output
The notebook prints:
- Initial facts
- Newly inferred facts
- Final knowledge base facts
- Final access decision
