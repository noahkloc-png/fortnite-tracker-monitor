import urllib.request
from datetime import datetime

URL = "https://fortnitetracker.com/fortnite/profile/epic/q%D0%BEvbot%2077%C7%83/matchmaking/overview"

request = urllib.request.Request(
    URL,
    headers={"User-Agent": "Mozilla/5.0"}
)

try:
    response = urllib.request.urlopen(request, timeout=20)
    print(datetime.now(), "Profil erreichbar:", response.status)
except Exception as error:
    print("Fehler:", error)
