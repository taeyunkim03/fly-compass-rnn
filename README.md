# Fly Compass vs. Trained RNN

Does a recurrent neural network trained only to track heading rediscover the fruit fly's ring attractor? We reproduced the ring attractor model from Kim et al. (2017) in Python and compared it with an RNN we trained on a heading task.

The full write-up is in [final_report.pdf](final_report.pdf).

## What we found

- The RNN represents heading on a ring and tracks it well, with a mean error of about 5 degrees on held-out trials.
- Units with similar preferred headings are more strongly connected than chance (1,000 shuffles, p = 0.001).
- Without input, the ring attractor model holds its heading, but the RNN drifts toward a few resting headings, as Seung (1996) describes for imperfectly tuned networks.

![The trained RNN's states form a ring ordered by heading](figures/dynamics_ring_test_rnn.png)

*Left, each point is the RNN's state at one heading, and together they form a ring in heading order. Right, the first two components hold about 90% of the variance.*

## Folders

| Folder | Contents |
|---|---|
| `src/` | Python code for the ring attractor model, the RNN and the analysis functions |
| `notebooks/` | One notebook per experiment, with results |
| `models/` | Saved weights of the trained RNN |
| `figures/` | Figures from the notebooks |

## Team

Final project for AMATH 422/522 at the University of Washington, Autumn 2026.

- Taeyun Kim: ring attractor reproduction and connectivity shuffle control
- Ariel Shani: dynamics analysis
- Dino de Raad: RNN and training
- Daniel Renteria: connectivity analysis

## References

- Kim, S. S., Rouault, H., Druckmann, S., & Jayaraman, V. (2017). Ring attractor dynamics in the Drosophila central brain. *Science*, 356(6340), 849-853. https://doi.org/10.1126/science.aal4835
- Cueva, C. J., Wang, P. Y., Chin, M., & Wei, X. X. (2019). Emergence of functional and structural properties of the head direction system by optimization of recurrent neural networks. *arXiv preprint* arXiv:1912.10189. https://arxiv.org/abs/1912.10189
- Seung, H. S. (1996). How the brain keeps the eyes still. *Proceedings of the National Academy of Sciences*, 93(23), 13339-13344. https://doi.org/10.1073/pnas.93.23.13339

The ring attractor model in `src/ring_model.py` is based on the authors' code at https://github.com/hrouault/RingAttractor. The RNN in `src/rnn.py` is similar to the one in Cueva et al. (2019).
