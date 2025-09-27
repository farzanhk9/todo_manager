# ✅ Simple To-Do List Manager
import json
import os

FILENAME = "todo.json"

def load_tasks():
    if os.path.exists(FILENAME):
        with open(FILENAME, "r", encoding="utf-8") as f:
            return json.load(f)
    return []

def save_tasks(tasks):
    with open(FILENAME, "w", encoding="utf-8") as f:
        json.dump(tasks, f, indent=4, ensure_ascii=False)

def add_task(tasks):
    task = input("Enter new task: ")
    tasks.append({"task": task, "done": False})
    print(f"✅ Task '{task}' added.")
    save_tasks(tasks)

def list_tasks(tasks):
    if not tasks:
        print("📭 No tasks yet.")
        return
    print("\n=== Your To-Do List ===")
    for i, t in enumerate(tasks, 1):
        status = "✔️" if t["done"] else "❌"
        print(f"{i}. {t['task']} [{status}]")

def mark_done(tasks):
    list_tasks(tasks)
    if not tasks:
        return
    num = int(input("Enter task number to mark done: "))
    if 1 <= num <= len(tasks):
        tasks[num - 1]["done"] = True
        print(f"🎉 Task '{tasks[num-1]['task']}' marked as done.")
        save_tasks(tasks)
    else:
        print("⚠️ Invalid number.")

def delete_task(tasks):
    list_tasks(tasks)
    if not tasks:
        return
    num = int(input("Enter task number to delete: "))
    if 1 <= num <= len(tasks):
        removed = tasks.pop(num - 1)
        print(f"🗑 Deleted task: {removed['task']}")
        save_tasks(tasks)
    else:
        print("⚠️ Invalid number.")

def main():
    tasks = load_tasks()
    while True:
        print("\n=== TO-DO MANAGER ===")
        print("1. Add task")
        print("2. List tasks")
        print("3. Mark task as done")
        print("4. Delete task")
        print("5. Exit")

        choice = input("Choose: ")
        if choice == "1":
            add_task(tasks)
        elif choice == "2":
            list_tasks(tasks)
        elif choice == "3":
            mark_done(tasks)
        elif choice == "4":
            delete_task(tasks)
        elif choice == "5":
            print("👋 Goodbye!")
            break
        else:
            print("⚠️ Invalid choice!")

if __name__ == "__main__":
    main()

