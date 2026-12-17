# Forest

Forest is an open network where strangers can find and trust each other with no platform in the middle.

Two things make that work, and they usually pull against each other. Each profile has one real person behind it, checked once, so someone who cheats cannot just start over. And each profile belongs to that person, so nobody can lock them in. Everything else a platform does (storing, checking, ranking) is a service anyone can run and anyone can leave.

The story of why is at [forest.foundation](https://forest.foundation). This page is the map: what the parts are, how they fit, and where to push on them. Forest's own words are defined once, in [Words](https://github.com/foundationforest/standards/blob/main/WORDS.md).

> **Test network.** Forest is a test network for now. It is free to use, and everything in it will be deleted before the real launch. What runs differently until then is under [On the test network](#on-the-test-network). Read it, try it, break it.

## How a deal moves through it

1. The app makes your **seed**: one secret, kept behind a passkey on your device. From it, it makes a separate profile for each role you play, say `tutoring/tutor`.
2. A **verifier** checks your face once and signs a number that only your seed can make. Your device turns that into a proof on each profile: a checked person is behind this one, and which verifier checked them. Not who you are.
3. You post a listing: a small signed entry in your profile's folder. A **host** keeps the folder online, and the market's **shape** says what a listing holds.
4. An **index** reads the host, checks the entry and the proof itself, and lists it.
5. Someone finds it, on the index or through their AI, and writes to you at your host. The conversation stays there, locked (encrypted).
6. Before you deal, you each give the other a **handshake**: a signed note that lets them review you. Then you make the deal. A review lives in its writer's folder, so the other side cannot erase it. Our index counts a review only when it includes a handshake.

## The layers

Each step above is one layer, with its own rules and, where one is needed, a copy we run. They are the same layers as on [forest.foundation](https://forest.foundation).

| Layer | What it does | The rules everyone shares | Where it runs |
|---|---|---|---|
| Profiles | One secret on your device, your seed, makes a separate profile for each role you play, such as tutor or guest. By design nothing ties a profile to your others; only what you choose to put in two of them can. | [standards/keys](https://github.com/foundationforest/standards/tree/main/keys) | On your device, in the [app](https://github.com/foundationforest/app) |
| Verification | A verifier checks once that you are one real person. Using its signature, your device proves on each profile that a checked person is behind it, without showing who that person is. | [standards/verifiers](https://github.com/foundationforest/standards/tree/main/verifiers) | Our [verifier](https://github.com/foundationforest/services/tree/main/verifier) |
| Storage | A host keeps each profile's folder of signed listings, reviews and files online, so the host can hide an item but can never fake one. It also carries your messages, locked (encrypted) so it cannot read them. | [standards/hosts](https://github.com/foundationforest/standards/tree/main/hosts) | Our [host](https://github.com/foundationforest/services/tree/main/host) |
| Ranking | An index reads the hosts it chooses, checks every signature and proof itself, and ranks what it finds. Each index ranks its own way; ours publishes its formula. | [standards/indexes](https://github.com/foundationforest/standards/tree/main/indexes) | Our [index](https://github.com/foundationforest/services/tree/main/index) |
| Markets | A shape is a small file saying what a listing and a review hold in one market, such as tutoring or selling things you own, so every service can read every listing. | [shapes](https://github.com/foundationforest/shapes) | Nowhere: they are files |
| Payments | Not live yet. Code on a public chain will hold the money until the terms both sides agreed are met, with no service in the middle. For now people pay each other directly. | [standards/payments](https://github.com/foundationforest/standards/tree/main/payments) | Nowhere yet |
| App | Puts every layer in one place: screens for you, and a connector (an MCP server) so the AI you already use can search, post and message for you. It holds your seed. | | Our [app](https://github.com/foundationforest/app): the screens in your browser, the connector on our server |

## What changes when the profiles are yours

On a platform, your profile, your reviews and your customers stay inside it. So it can raise its fees or sell the top spots, and you stay anyway. And anyone who wants to do better starts from nothing: no people, no listings, no reviews.

Here they are yours: signed with your key, and open for anyone to read. Two things follow.

- **A service keeps you only by serving you well.** You can leave any of them and keep your profiles ([Leaving](#leaving) says what each costs), so one that turns greedy or careless is one people can walk away from.
- **Whoever wants to do better starts with the whole network.** A new index can read every listing and review on its first day. A new app can open any seed. A new host can take any folder. Doing one part better does not mean gathering a crowd first.

The same goes for what is missing. Settling a dispute, covering a deal that goes wrong, delivering a parcel: none of it has to come from us. Each can be a service anyone builds, for people who are already here. And each deal takes only what it needs. On a platform, every fee pays for the referee, whether your deal needs one or not. Here a big deal can add a guarantee, and a haircut does not pay for it. Your AI can put together the pieces each deal needs. (The parked [payments](https://github.com/foundationforest/standards/tree/main/payments) escrow already leaves room for an arbiter both sides choose.)

Markets add up the same way. A market is one small file, and every market shares the same people, the same checks and the same trust. A community that joins for one thing brings its people to every other, so a new market does not start from nothing, as a new platform does.

All of it needs people. Nobody has to leave a platform to join: posting here costs a fraction of a cent, and your AI can do it for you. The more who join, the more there is to build for, and better services bring more people. That loop has not started. We built a first version of every part so there is something to use, and something to improve.

## Staying accountable

A person has many profiles, and nothing public links them. So what stops a cheat from dropping a bad profile and starting clean? Three things:

- **One person, one check.** Our verifier tries to check each person only once: a face it already holds is refused on a second seed. Someone who deletes their face can be checked again later on a new seed, which starts with no trust and no reviews. An ID check cannot be repeated on a new seed for five years, and our index counts it for more. Neither is airtight, and the verifier's Limits say where.
- **One profile per role.** A seed makes exactly one profile for each role in each market. There is no second tutor profile to switch to.
- **Reports follow the person.** A report says someone dealt dishonestly. Your device proves the total of reports across all your verified profiles, without showing which profiles they are. Trust works the same way: it is earned once, among people who know you, and a proof carries it to each of your profiles.

## Keeping services honest

The rules take away the worst of what a service could do to you unseen: fake what you wrote, or read what is locked. Most of what is left shows, and each service is only worth something while people choose it. What does not show is listed in each part's Limits.

| Service | It cannot | It still could | What answers that |
|---|---|---|---|
| A host | Fake or change what you wrote: every reader checks your signature. Read what is locked. | Hide an entry, raise its price, go down. | It earns on most writes, so it wants your folder. A profile can name several hosts, so you can add another, or move. |
| A verifier | Learn which profiles are yours. Make a proof in your name. Take back a signature you hold. | Sign for people who do not exist. Nobody sees that happen. | It shows later, in what those people do, and every proof names the verifier that signed it. Each index decides how much that verifier counts, down to nothing. |
| An index | Pass off a fake listing or review: anyone can check each one at its host. Learn which profiles are yours. Hold anything private of yours: what it remembers, it publishes. | Rank unfairly, hide people, write wrong numbers. | Everything it reads is public, so anyone can run another on the same data, and reading another costs you nothing. Ours publishes its formula and its inputs, so a wrong answer can be shown wrong. |
| An app | Nothing: it holds your seed. | Anything, as you. | This is the part you have to trust. Ours is open source and runs in your browser, so you trust what our server sends you. Your seed opens in any other app. |

## Leaving

This is how you leave each part, and what it costs.

| To leave | You do this | You keep | It costs |
|---|---|---|---|
| An app | Open your seed, written as 24 words, in another app | Everything | Nothing |
| A host | Update your profile to name the new host, and copy your folder there. Our app cannot do this yet: it comes with a second host | Your profile, everything in it, and what others wrote about you | Sending it all again. What you prepaid there, and your conversations, stay at the old host |
| A verifier | Get checked by another | Your profiles | A new check. Each index decides which verifiers count |
| An index | Read another | Everything: an index holds nothing private of yours | Nothing |
| An AI app | End the key you gave it | | The few credits it had not spent |

## Where it is weakest

**People.** A network is worth what the people in it make it, and this one starts empty. So does your trust: it comes from people you know joining and connecting with you. And until people come, nobody else has a reason to run a service. Today there is one host, one verifier and one index, and we run all three, so leaving becomes real only when others exist. A second index would start with every listing and review, nothing in the rules stops it from charging, and once there are people to serve, any app or AI that wants to answer them well has a reason to run one. None exists yet. This is the one weakness code cannot fix.

**Gaps that can be closed, by us or by anyone:**

- Nobody settles a dispute. A report counts on its writer's word: it needs a handshake and weighs more the more its writer is trusted, but no one checks whether it is fair.
- The proofs rest on a one-time setup (a trusted setup) that one party made: us. Whoever kept its secret could fake a proof. A public setup is planned before anyone else's service relies on them.
- A conversation lives at one host. If that host goes away, the thread is lost unless your app kept a copy.

**Trade-offs we chose:**

- No service holds your seed, so nobody can reset it. Your passkey sits in your password manager, usually on all your devices, and you can also write your seed down as 24 words. Lose all of them and your profiles are gone.
- Anyone can run a verifier, so a person could get checked at each with a new seed. Each index answers that by choosing which verifiers it counts, and how much.
- A report needs a handshake, so nobody can report a stranger. But it only helps if you ask for the other side's before the deal: without it, our index does not count your report.

Each part's README has its own Limits section, in full.

## On the test network

Everything in Forest today is deleted before the real launch. Until then, a few things run differently, and this list is the one place that says which. The standards stay the same; what differs is how we run our services and the app. The list comes off at the real launch.

| What | On the test network | At the real launch |
|---|---|---|
| The ID check | Off: the free face check is the only way in. Lose your seed and you cannot be checked again | Paid, at the price in the verifier's README |
| Credits | Only the gift that comes with the face check; none for sale | Packs for sale too, at the prices in the host's README |
| Deleting your face | At once, with no undo, so the same person can be checked again on a new seed right away | After a wait, so starting over is slow; how long is decided before the real launch |
| Handshakes | Your first message to someone carries your handshake by itself | Decided before the real launch |
| Connections, proofs and reports | Hidden in the app, and left out of what the connector tells your AI: connecting with people you know, which is where trust comes from, sending a proof in a conversation, and reporting someone | Shown |
| Test people | Made-up people fill each market. Their listings and reviews end in "(test)", our index and app count them as face-checked, and one writes once to each new person's market profile, answers once when they reply, and reviews them | Gone |
| Markets | 8, each with test listings | Which markets, and how they are split, decided before the real launch |
| Backups | None: if a server's disk is lost, what it held is gone | Backed up; how is decided before the real launch |

## Try it, read it, break it

- **Try it:** [app.forest.foundation](https://app.forest.foundation). The free face check is the way in: it comes with the credits that pay for what you post and send. Then make a profile, post, message, or connect your AI. A listing or review that ends in "(test)" comes from a made-up test person, so there is something to find. Without the check you can still search, at [index.forest.foundation](https://index.forest.foundation), and read everything the hosts serve.
- **Read it:** [standards](https://github.com/foundationforest/standards) for the rules, then [services](https://github.com/foundationforest/services) for how ours run.
- **Break it:** open an issue on the repo the part lives in. No GitHub account? Write to support@forest.foundation.

Forest is built by the Forest Foundation, a non-profit run for now by its one founder. Only storage and verification will charge, just enough to keep it running, and the foundation's finances will be public. Everything is open source.
