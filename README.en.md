![YBSK Trip Platform · Erzurum and Palandöken](gorseller/kapak.png)

**A mobile guide to the route, group announcements and check-ins for a university trip.**

[**Start the screenshot tour →**](docs/rota.md) &nbsp; · &nbsp; [Türkçe](README.md)

## Mobile experience

[**Browse all 49 screenshots →**](docs/galeri.md) &nbsp; · &nbsp; [Organizer tools](docs/galeri.md#grup-12)

### From check-in to the souvenir ticket

<p align="center">
  <a href="gorseller/bugun.jpg"><img src="gorseller/bugun.jpg" width="32%" alt="Today"></a>
  <a href="gorseller/otobus.jpg"><img src="gorseller/otobus.jpg" width="32%" alt="At the stop"></a>
  <a href="gorseller/bilet.jpg"><img src="gorseller/bilet.jpg" width="32%" alt="Download ticket"></a>
</p>

### Walking route, passport and camera

<p align="center">
  <a href="docs/rota.md"><img src="gorseller/rota.jpg" width="32%" alt="Route map"></a>
  <a href="docs/pasaport.md"><img src="gorseller/pasaport.jpg" width="32%" alt="Travel passport"></a>
  <a href="docs/kadraj.md"><img src="gorseller/kadraj.jpg" width="32%" alt="YBSK photo gallery"></a>
</p>

### Behind the scenes

<p align="center">
  <a href="gorseller/kisayollar.jpg"><img src="gorseller/kisayollar.jpg" width="32%" alt="Shortcuts"></a>
  <a href="gorseller/hizli-duyuru.jpg"><img src="gorseller/hizli-duyuru.jpg" width="32%" alt="Announcement"></a>
  <a href="gorseller/arac-yoklama.jpg"><img src="gorseller/arac-yoklama.jpg" width="32%" alt="Attendance"></a>
</p>

The gallery includes 34 participant views and 15 organizer views, captured in an isolated copy with sample data.

[**Browse all 49 screenshots →**](docs/galeri.md) &nbsp; · &nbsp; [Organizer tools](docs/galeri.md#grup-12)

## The trip

On a group trip, the person exploring the city needs walking directions while the organizer needs to know who has boarded each bus. I designed a QR-accessible guide for the Karadeniz Technical University Management Information Systems Club’s trip to Erzurum and Palandöken on 19 December 2026.

| Participants | Organizers |
| --- | --- |
| Explore eight cultural stops and request walking directions. | Update the itinerary and mark the current bus stop. |
| Stamp a travel passport and share photos or short videos by stop. | Review submissions and remove posts when needed. |
| Check the meeting countdown and confirm attendance. | Send announcements, adjust meeting times and review check-ins by vehicle. |

## My role

I mapped the needs of students and organizers, designed mobile flows and developed the prototype with AI assistance. I prioritized changes to meeting times, check-ins across multiple vehicles and the mobile camera experience.

## Design decisions

- **Separate the group itinerary from the walking route.** Students can choose their own stops without changing the shared bus schedule.
- **Save stamps in the browser.** A visitor can track progress without an account. Clearing browser data also clears the stamps.
- **Separate personal and shared actions.** Organizers manage attendance. Participants choose whether to share their location.

The interface uses React and TypeScript. Server-side services handle the trip schedule, feedback, attendance and media storage.

> This portfolio uses real application screens with isolated sample data and an illustrated cover. It contains no application source, participant records or private media.
