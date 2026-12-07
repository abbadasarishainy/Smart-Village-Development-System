# Smart-Village-Development-System
Smart Village Development System

# Smart Village Development System
# Created using Python

village = {
    "Education": "Government School",
    "Health": "Primary Health Center",
    "Agriculture": "Smart Farming",
    "Water": "Available",
    "Electricity": "24 Hours"
}

print("=" * 45)
print("       SMART VILLAGE DEVELOPMENT")
print("=" * 45)

for facility, status in village.items():
    print(f"{facility:<15}: {status}")

print("-" * 45)

facilities = len(village)
print("Total Facilities:", facilities)

if all(status != "Not Available"
       for status in village.values()):
    print("Village Status: Developing Successfully!")
else:
    print("Village Status: Needs Improvement")

print("=" * 45)
print("Together We Build a Smart Village!")
