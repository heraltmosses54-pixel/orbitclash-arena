# OrbitClash Arena — streamer skill tournaments with the prize locked on Stellar

Streamers promise prizes in chat and pay manually afterwards, so viewers cannot know the prize is real. OrbitClash locks sponsor prize first in Stellar weighted-multisig escrow, viewers enter free, same seeded 45-second skill match, winner claims one-time code. Sponsor+code rejected tx_bad_auth.

## Run
Unzip `orbitclash-arena.zip`, then:

```bash
npm install && npm start
# localhost:4173
npm run proof
npm test # 4/4
```

## On-chain proof
- Create: `4ea6b027b70f826c2a4d43d61afa98da531e686bcae24fd4916a278884c687fe`
- Lock: `8e8edf588b3ec17696534d25174bc39a3aac9582b2b2d9ae48cbe321514727ba`
- Winner: `29604252100a2c818fccfa2229cd67e9a1244bf75f0f85489fe2e7186c8cb23d`

Honest scope: UI demo, proof script on-chain.

## Screenshots
![Lobby](lobby.png)
![Play](play.png)
![Results](results.png)
