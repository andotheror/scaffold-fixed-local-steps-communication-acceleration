# Fixed Local Steps Accelerate Communication: SCAFFOLD and ProxSkip Without Coin Flips

[Paper](main.pdf) | [Paper page](https://andotheror.github.io/p/fixed-local-steps-accelerate-communication-scaffold-proxskip.html) | [DOI](https://doi.org/10.5281/zenodo.25776896)

Do local gradient steps accelerate communication in federated learning without random communication times?

Yes, for plain SCAFFOLD with exact gradients and full participation. ProxSkip and Scaffnew need O(√κ log(1/ε)) communication rounds for the condition number κ, but they communicate after a random number of local steps. The paper proves that SCAFFOLD with persistent control variates and about √κ fixed local steps of size 1/L per round needs the same optimal order of rounds, for arbitrarily heterogeneous clients. If the control variates are recomputed from gradients at the server point, at least of the order κ rounds are necessary. Clients can make different numbers of steps if averaging and control updates use inverse-work weights. The usual average weighted by data can diverge in the worst case. Local Exact-Diffusion on a network with spectral gap λ ≥ 1/κ needs O(√(κ/λ) log(1/ε)) gossip rounds.

Keywords: federated learning, SCAFFOLD, ProxSkip, Scaffnew, communication complexity, local gradient steps, control variates, unequal local work, decentralized optimization, exact diffusion, proximal gradient method, condition number

The [first release](main_old_2026-12-29.pdf) of December 29, 2026 remains available ([DOI](https://doi.org/10.5281/zenodo.25769335)).

[Programs](supplement.zip)
