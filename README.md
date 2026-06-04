from operator import itemgetter

participants = []
scores = {}


points_system = {
    1: 10,
    2: 8,
    3: 6,
    4: 4,
    5: 2
}

events = [
    "Event 1",
    "Event 2",
    "Event 3",
    "Event 4",
    "Event 5"
]

def add_participant():
    print("\n=== ADD PARTICIPANT ===")

    name = input("Enter participant/team name: ")

    print("Entry Types:")
    print("1. Individual")
    print("2. Team")
    print("3. One Event Only")

    entry_choice = input("Choose entry type: ")

    if entry_choice == "1":
        entry_type = "Individual"

    elif entry_choice == "2":
        entry_type = "Team"

    elif entry_choice == "3":
        entry_type = "One Event Only"

    else:
        print("Invalid choice.")
        return

    participant = {
        "name": name,
        "type": entry_type
    }

    participants.append(participant)

    scores[name] = [0, 0, 0, 0, 0]

    print(f"{name} added successfully!")

def record_scores():
    print("\n=== RECORD SCORES ===")

    if len(participants) == 0:
        print("No participants added.")
        return

    for participant in participants:

        print(f"\nEntering scores for {participant['name']}")

        for i in range(len(events)):

            while True:
                try:
                    score = int(input(f"Enter points for {events[i]}: "))

                    if score < 0:
                        print("Score cannot be negative.")

                    else:
                        scores[participant['name']][i] = score
                        break

                except ValueError:
                    print("Please enter a valid number.")


def calculate_totals():

    totals = {}

    for name, score_list in scores.items():
        totals[name] = sum(score_list)

    return totals

def display_rankings():

    print("\n=== TOURNAMENT LEADERBOARD ===")

    totals = calculate_totals()

    rankings = sorted(totals.items(), key=itemgetter(1), reverse=True)

    position = 1

    for participant, total in rankings:

        print(f"{position}. {participant} - {total} points")

        position += 1

def display_participants():

    print("\n=== PARTICIPANTS ===")

    if len(participants) == 0:
        print("No participants registered.")

    else:
        for participant in participants:
            print(f"Name: {participant['name']}")
            print(f"Type: {participant['type']}")
            print("-------------------------")

def search_participant():

    print("\n=== SEARCH PARTICIPANT ===")

    search_name = input("Enter participant name: ")

    found = False

    for participant in participants:

        if participant["name"].lower() == search_name.lower():

            print("\nParticipant Found")
            print(f"Name: {participant['name']}")
            print(f"Type: {participant['type']}")
            print(f"Scores: {scores[participant['name']]}")

            found = True

    if not found:
        print("Participant not found.")

def save_results():

    print("\n=== SAVE RESULTS ===")

    file = open("tournament_results.txt", "w")

    totals = calculate_totals()

    rankings = sorted(totals.items(), key=itemgetter(1), reverse=True)

    file.write("TOURNAMENT RESULTS\n")
    file.write("===================\n\n")

    position = 1

    for participant, total in rankings:

        file.write(f"{position}. {participant} - {total} points\n")

        position += 1

    file.close()

    print("Results saved successfully.")


def main():

    while True:

        print("\n===================================")
        print(" TOURNAMENT SCORING SYSTEM ")
        print("===================================")

        print("1. Add Participant")
        print("2. Record Scores")
        print("3. Display Rankings")
        print("4. Display Participants")
        print("5. Search Participant")
        print("6. Save Results")
        print("7. Exit")

        choice = input("Enter your choice: ")

        if choice == "1":
            add_participant()

        elif choice == "2":
            record_scores()

        elif choice == "3":
            display_rankings()

        elif choice == "4":
            display_participants()

        elif choice == "5":
            search_participant()

        elif choice == "6":
            save_results()

        elif choice == "7":
            print("Exiting program...")
            break

        else:
            print("Invalid choice. Please try again.")


main()
