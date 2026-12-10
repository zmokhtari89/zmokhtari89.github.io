+++
title = "Zigzag"
description = "Physics games for children, where the way to the goal is never unique and rarely straight."
date = 2026-12-04
weight = 6

[extra]
thumbnail = "thumb.jpg"
tags = ["JavaScript", "HTML5 Canvas", "Matter.js", "Game Design", "Physics"]
+++

How do we learn to solve problems as children? This question strikes me more and more, especially now that AI is quickly changing how adults think and solve problems<sup>[[1]](https://doi.org/10.3390/soc15010006)</sup>, and may soon change how children do. I believe the basis is laid early, in broad, unguided exploration: at home with toys, or outside in a playground<sup>[[2]](https://doi.org/10.1098/rstb.2019.0502)</sup>. Yet once children meet digital media, this freedom shrinks: most games lead them with tutorials, arrows and "tap here"s, and keep them going with coins, stars and fanfare, rewards that tend to erode the very motivation they are meant to build<sup>[[3]](https://doi.org/10.1037/0033-2909.125.6.627)</sup>.

The games I design here try the opposite: small physics playgrounds where nothing moves without a cause. A child pokes at the world and finds out which rules hold in it. Nobody announces a task. Sooner or later, by accident, by curiosity or by following the firefly's hints, a child notices that something wants doing, and decides to help. The firefly only lights things up and never says what to do, which keeps the game closer to guided play than to instruction<sup>[[4]](https://doi.org/10.1111/cdev.13730)</sup>. And there is no single right answer: blow the apple off the tree with wind, sail it across the pond in a drawn boat, launch it with a seesaw, pull it with a magnet, or find a way I never thought of. The way to the goal is rarely straight: it zigzags through tries, misses and second ideas, and each child's zigzag is their own. Physics is the only rulebook, so every idea that works is a real solution, and inventing your own solution before being shown one leads to deeper learning<sup>[[5]](https://doi.org/10.3102/00346543211019105)</sup>.

There are two scenes so far. In *An Apple for the Hedgehog*, children use forces and materials to bring apples across a pond. In *The Mouse's Key*, they explore air: what happens to a balloon, to marshmallows and to music when the air around them is taken away. More scenes, with different rules, will follow. The games run in any browser, written in plain JavaScript on HTML5 Canvas with the open-source 2D physics engine [Matter.js](https://brm.io/matter-js/); gravity, wind, buoyancy, magnetism and air pressure are rewritten as explicit forces.

<div class="columns is-centered mt-5 mb-5">
  <div class="column is-5">
    <a href="hedgehog/" class="card-link">
      <div class="card">
        <div class="card-image">
          <figure class="image is-4by3">
            <img src="thumb.jpg" alt="An Apple for the Hedgehog" />
          </figure>
        </div>
        <div class="card-content">
          <p class="title is-5">▶ An Apple for the Hedgehog</p>
        </div>
      </div>
    </a>
  </div>
  <div class="column is-5">
    <a href="mouse/" class="card-link">
      <div class="card">
        <div class="card-image">
          <figure class="image is-4by3">
            <img src="thumb-mouse.jpg" alt="The Mouse's Key" />
          </figure>
        </div>
        <div class="card-content">
          <p class="title is-5">▶ The Mouse's Key</p>
        </div>
      </div>
    </a>
  </div>
</div>

## References

1. M. Gerlich, *AI tools in society: impacts on cognitive offloading and the future of critical thinking*, Societies **15**, 6 (2025). [doi.org/10.3390/soc15010006](https://doi.org/10.3390/soc15010006)
2. A. Gopnik, *Childhood as a solution to explore–exploit tensions*, Phil. Trans. R. Soc. B **375**, 20190502 (2020). [doi.org/10.1098/rstb.2019.0502](https://doi.org/10.1098/rstb.2019.0502)
3. E. L. Deci, R. Koestner, R. M. Ryan, *A meta-analytic review of experiments examining the effects of extrinsic rewards on intrinsic motivation*, Psychological Bulletin **125**, 627 (1999). [doi.org/10.1037/0033-2909.125.6.627](https://doi.org/10.1037/0033-2909.125.6.627)
4. K. Skene et al., *Can guidance during play enhance children's learning and development in educational contexts? A systematic review and meta-analysis*, Child Development **93**, 1162 (2022). [doi.org/10.1111/cdev.13730](https://doi.org/10.1111/cdev.13730)
5. T. Sinha, M. Kapur, *When problem solving followed by instruction works: evidence for productive failure*, Review of Educational Research **91**, 761 (2021). [doi.org/10.3102/00346543211019105](https://doi.org/10.3102/00346543211019105)
