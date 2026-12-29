# Fixed Local Steps Accelerate Communication: SCAFFOLD and ProxSkip Without Coin Flips

[Paper](main.pdf) | [Paper page](https://andotheror.github.io/p/fixed-local-steps-accelerate-communication-scaffold-proxskip.html) | [DOI](https://doi.org/10.5281/zenodo.25769335)

Do local gradient steps accelerate communication in federated learning without random communication times?

Yes, for the plain SCAFFOLD method with exact gradients and full participation. ProxSkip and Scaffnew need O(√κ log(1/ε)) communication rounds for the condition number κ, but they communicate after a random number of local steps. The known bound for SCAFFOLD, which uses a fixed number of steps, was O(κ log(1/ε)). The paper proves that SCAFFOLD with persistent control variates and about √κ local gradient steps of size 1/L in every round needs only O(√κ log(1/ε)) rounds, for arbitrarily heterogeneous clients.

Keywords: federated learning, SCAFFOLD, ProxSkip, Scaffnew, communication complexity, local gradient steps, control variates, distributed optimization, proximal gradient method, condition number

[Programs](supplement.zip)
