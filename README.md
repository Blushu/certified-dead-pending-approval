# Certified Dead (Pending Approval)

> A Kafkaesque ghost comedy about navigating the bureaucratic nightmare of the afterlife

*"Papers, Please" meets "The Stanley Parable"*

## 🎮 Game Concept

You've died. Congratulations! But to officially become a ghost, you need to fill out **Form 27-B**. 

The problem? Form 27-B requires a signature from your living self. 

Navigate 9 circles of bureaucratic hell, each more absurd than the last, as you collect signatures, stamps, and approvals from departments that contradict each other, reference non-existent forms, and send you in endless loops.

## 🎯 Core Gameplay Loop

### Phase 1: Exploration
- Navigate isometric office environments
- Click on desks, filing cabinets, and NPCs to interact
- Discover clues, loopholes, and bureaucratic workarounds
- Gather information needed for the form boss fight

### Phase 2: Puzzle Solving
- Collect signatures from various entities
- Find documents that don't exist
- Resolve contradictory requirements
- Navigate interdepartmental conflicts
- Talk to NPCs using branching dialogue trees

### Phase 3: Form Boss Fight
- Each circle ends with an increasingly absurd form to fill out
- Forms are actual HTML forms with trick questions, paradoxes, and impossible requirements
- Your choices affect the story and unlock different paths
- Multiple solutions with varying consequences

## 📚 Documentation

- **[The Nine Circles](./docs/circles.md)** - Detailed breakdown of each bureaucratic hell circle
- **[Art Style & Aesthetic](./docs/art-style.md)** - Visual design, UI/UX, and aesthetic guidelines
- **[Game Mechanics](./docs/mechanics.md)** - Systems, features, and gameplay mechanics

## 🛠️ Technical Stack

### Platform
- **Web-based browser game** (no download barrier)
- Cross-platform by default
- Easy to share and spread virally

### Framework & Tools
- **Svelte** - Reactive UI framework (lightweight and fast)
- **Inkjs** - Branching dialogue system (industry standard)
- **TailwindCSS** - Rapid UI development
- **Framer Motion** - Satisfying animations (stamps, paper shuffling)
- **Howler.js** - Sound effects and music
- **Vite** - Build tool and dev server

### Gameplay Style
**Hybrid approach:**
- Isometric/2.5D office environments for navigation
- Point-and-click interaction with objects and NPCs
- Ink-powered branching dialogue trees
- Real HTML forms as boss fights
- Inventory system for stamps and documents

### Visual Style
Isometric office rooms with:
- Click to move between areas
- Click NPCs/objects for interactions
- Dialogue appears in UI panels
- Forms pop up as overlays
- Monochromatic with pops of color (stamps)

## 🎲 Gameplay Flow Example

```
1. Player sees isometric office with 3 desks
2. Click on Receptionist desk → Ink dialogue starts
3. Receptionist mentions you need Form 27-B
4. Click on Filing Cabinet → Find partial form
5. Click on other NPCs → Gather information
6. Click on "Submit Form" desk → Boss fight (HTML form) appears
7. Fill out absurd form → Results affect next circle
8. Receive stamp → Progress to next circle
```

## 📝 Development Roadmap

### Phase 1: Prototype ✅ (Current)
- [x] Project setup and documentation
- [ ] Build Circle 1 (Intake Department)
- [ ] Implement basic form mechanics
- [ ] Test core gameplay loop
- [ ] Basic isometric office view
- [ ] Ink dialogue integration

### Phase 2: Core Game
- [ ] Implement all 9 circles
- [ ] Create all form boss fights
- [ ] Write dialogue for all NPCs
- [ ] Implement karma system
- [ ] Build inventory/stamp collection

### Phase 3: Polish
- [ ] Art and animations
- [ ] Sound design (office ambience, stamps, typewriters)
- [ ] Music (elevator music from hell)
- [ ] Playtesting and balancing
- [ ] Accessibility options

### Phase 4: Launch
- [ ] Deploy to web
- [ ] Marketing (ironic bureaucratic forms)
- [ ] Community feedback
- [ ] Post-launch content

## 🎭 Tone & Writing

- **Absurdist comedy**: Kafka meets Monty Python
- **Deadpan delivery**: NPCs treat absurdity as normal
- **Dark humor**: Death is the setup, bureaucracy is the punchline
- **Relatable frustration**: Everyone has dealt with bad bureaucracy
- **Surprising warmth**: Some NPCs are genuinely trying to help
- **Meta-awareness**: Characters occasionally acknowledge the absurdity

## 🎯 Target Audience

Fans of:
- Papers, Please
- The Stanley Parable
- Disco Elysium
- Undertale
- Portal (humor style)
- Anyone who's suffered through real bureaucracy

## 🚀 Getting Started

```bash
# Install dependencies
npm install

# Run development server
npm run dev

# Build for production
npm run build
```

## 📄 License

TBD

---

**Status**: 🚧 In Development - Phase 1 (Prototype)

**Current Branch**: `main`
