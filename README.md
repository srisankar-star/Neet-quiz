# Neet-quiz
NEET Quiz App 🔥  Features: - Timer (60 sec) - Negative marking - Multiple questions
import time

print("🔥 Welcome to NEET Quiz App 🔥\n")
print("You have 60 seconds for each question")
print("+1 for correct, -0.25 for wrong\n")

score = 0

questions = [
    {
        "q": "What is powerhouse of the cell?",
        "options": ["a) Nucleus", "b) Mitochondria", "c) Ribosome"],
        "ans": "b"
    },
    {
        "q": "Unit of heredity?",
        "options": ["a) Gene", "b) Cell", "c) Tissue"],
        "ans": "a"
    },
    {
        "q": "Which vitamin is produced by sunlight?",
        "options": ["a) Vitamin A", "b) Vitamin C", "c) Vitamin D"],
        "ans": "c"
    },
    {
        "q": "Heart has how many chambers?",
        "options": ["a) 2", "b) 3", "c) 4"],
        "ans": "c"
    },
    {
        "q": "Which organ filters blood?",
        "options": ["a) Liver", "b) Kidney", "c) Lung"],
        "ans": "b"
    }
]

for i, q in enumerate(questions):
    print(f"\nQ{i+1}: {q['q']}")
    for opt in q["options"]:
        print(opt)

    start_time = time.time()
    ans = input("Your answer: ")
    end_time = time.time()

    time_taken = end_time - start_time

    if time_taken > 60:
        print("⏱️ Time's up! ❌")
        score -= 0.25
    else:
        if ans.lower() == q["ans"]:
            print("Correct! ✅")
            score += 1
        else:
            print("Wrong ❌")
            score -= 0.25

print("\n🎯 Final Score:", score)
