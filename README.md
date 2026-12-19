# Orb

Orb is a self-care companion app for university students in Cambodia. The name comes from the Khmer word for "hug".

Each day the user checks in on how they feel, ticks small Habits and, when they want, does a short Exercise. These actions earn Energy, which moves their Companion, a pink pig, along a Journey through real Cambodian Provinces.

Orb is the capstone project of Group 6 at the Institute of Digital Technology, Cambodia Academy of Digital Technology (CADT).

## Status

**Design stage.** Capstone I (28 September to 16 December 2026) covered the research, the requirements and a high-fidelity prototype in Figma. There is no app code in this repository yet. The app will be built in Capstone II, from January to March 2027.

| Link | What it holds |
|---|---|
| [Figma prototype](https://www.figma.com/design/uuAlhJ793xcl0wTP8jCfr0/Orb?node-id=1-68) | The high-fidelity screens |
| [Project roadmap](https://internetonion.github.io/orb-roadmap/) | The phases of Capstone I and II |

## Main features

- **Check-in:** choose a mood in under 30 seconds, with optional Tags and a note.
- **Habits:** small actions linked to moments in the user's routine.
- **Space:** thirteen short Exercises grouped by six Needs (Calm down, Sleep better, Move, Be present, Connect, Grow), plus a Focus Session.
- **Journey:** the Companion travels between real places and brings back Postcards.
- **Streak with Rest Days:** two missed days a week are forgiven automatically.
- **Quests and Shop:** Quests pay Coins, which buy items such as Outfits. Coins never buy Energy or progress.
- **Journal and Insights:** past Check-ins and simple statistics about the user's own data.

## Planned technology

| Layer | Technology |
|---|---|
| Mobile app | Flutter and Dart, Android first |
| Local storage | SQLite on the phone |
| Backend API | Express with TypeScript |
| Database | PostgreSQL with Drizzle ORM |
| Sign-in | Google, or email and password |

## Team

- Nou Reaksmey
- Sot Noreaksattya
- Phea Sreynith
- Leu Leaphour
- So Channolly
- Thoung Socheata

Advisor: Ms. John Liza

Orb is a self-care tool. It does not diagnose and does not replace professional care.
