---
layout: page
title: FAQs
permalink: /faqs/
---

<details class="faq" open>
  <summary>Q: Do I need experience with real robots to participate in this challenge?</summary>
  <div class="faq-a"><p>A: Real robot experience is not required. The challenge is also designed for machine learning practitioners.</p></div>
</details>

<details class="faq">
  <summary>Q: Can I access the evaluation simulator?</summary>
  <div class="faq-a"><p>A: The evaluation simulator cannot be accessed by the participant of the challenge. The participants are allowed to access a limited amount of data daily from the simulator. All the rest of the code is available.</p></div>
</details>

<details class="faq">
  <summary>Q: Can I use standard robotics solutions for this challenge?</summary>
  <div class="faq-a"><p>A: Yes, classical robotics solutions are accepted.</p></div>
</details>

<details class="faq">
  <summary>Q: What types of machine learning algorithms can be used to solve this challenge?</summary>
  <div class="faq-a"><p>A: All types of machine learning approaches are allowed. Relevant approaches include, but are not limited to, reinforcement learning, supervised learning, adaptive control, sim-to-real approaches, and bayesian optimization.</p></div>
</details>

<details class="faq">
  <summary>Q: Is there any relevant publication on how to structure an Air Hockey agent?</summary>
  <div class="faq-a">
    <p>A: The literature on Air Hockey is quite rich. We can suggest the following papers from which the baselines and the environments have been built:</p>
    <ul>
      <li><em>Liu, P., Tateo, D., Bou-Ammar, H., &amp; Peters, J. (2021, September). Efficient and reactive planning for high speed robot air hockey. In 2021 IEEE/RSJ International Conference on Intelligent Robots and Systems (IROS) (pp. 586-593). IEEE.</em></li>
      <li><em>Liu, P., Tateo, D., Ammar, H. B., &amp; Peters, J. (2022, January). Robot reinforcement learning on the constraint manifold. In Conference on Robot Learning (pp. 1357-1366). PMLR.</em></li>
      <li><em>Liu, P., Günster, J., Funk, N., Gröger, S., Chen, D., Bou-Ammar, H., Jankowski, J., Marić, A., Calinon, S., Orsula, A., Olivares-Mendez, M., Zhou, H., Lioutikov, R., Neumann, G., Likmeta, A., Zhalehmehrabi, A., Bonenfant, T., Restelli, M., Tateo, D., Liu, Z., &amp; Peters, J. (2024, December). A retrospective on the Robot Air Hockey Challenge: Benchmarking robust, reliable, and safe learning techniques for real-world robotics. In Advances in Neural Information Processing Systems, 37 (pp. 9690–9726). Curran Associates, Inc.</em></li>
      <li><em>Kicki, P., Liu, P., Tateo, D., Bou-Ammar, H., Walas, K., Skrzypczyński, P., &amp; Peters, J. (2024). Fast kinodynamic planning on the constraint manifold with deep neural networks. IEEE Transactions on Robotics, 40, 277–297.</em></li>
      <li><em>Liu, P., Bou-Ammar, H., Peters, J., &amp; Tateo, D. (2025). Safe reinforcement learning on the constraint manifold: Theory and applications. IEEE Transactions on Robotics, 41, 3442–3461.</em></li>
    </ul>
  </div>
</details>

<details class="faq">
  <summary>Q: Will I be able to test my code on the real robot?</summary>
  <div class="faq-a"><p>A: Only the first four teams will be able to deploy their approach on the real robot in the Real-world Finals.</p></div>
</details>

<details class="faq">
  <summary>Q: How is the final ranking decided?</summary>
  <div class="faq-a"><p>A: The final ranking will be decided in the real-world Finals with a tournament, where the top four participants from the Simulated Tournament will face each other in a full game.</p></div>
</details>

<details class="faq">
  <summary>Q: What is the deadline for registration to the challenge?</summary>
  <div class="faq-a"><p>A: The deadline for registration is the end of the qualifying stage: {{ site.data.dates.registration_ends }}. Registrations will be accepted for all the duration of the qualifying stage.</p></div>
</details>

<details class="faq">
  <summary>Q: Which software is necessary for this challenge? Can I have more information about this software?</summary>
  <div class="faq-a"><p>A: The simulation environments are implemented using MJLab, which is built on MuJoCo Warp (MJWarp). You can find the documentation of MJLab <a href="https://mujocolab.github.io/mjlab/">here</a> and of MuJoCo Warp <a href="https://mujoco.readthedocs.io/en/latest/mjwarp/">here</a>.</p></div>
</details>
