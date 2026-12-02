+++
title = "Kinodynamic planning isn't so hard"
date = 2026-11-09
description = "Nonlinear differential constraints aren't real and they can't hurt you."
template = "post.html"
authors = ["Clayton Ramsey"]
draft = true
+++

Nonlinear differential constraints aren't real and they can't hurt you.

At least I don't let them hurt me any more.
Recently, our lab published a new project headed by Dr. Thai Duong, with whom I had the pleasure of collaborating.
The goal of the project was simple: can we plan for dynamical systems in millisecond-scale times?

If you prefer to read the paper, you can check it out on the [arXiv](TODO) or read the documentation in the project's [OMPL port](TODO).
Otherwise, let's dive right in.

**TODO fix links in intro**

## Motion planning like it's 1999

Among the most fundamental problems in robotics is _motion planning_: given a start state $q_s$ and an end state $q_g$, how does the robot get there without hitting anything?
There are a lot of ways of doing this, but one of the big family of motion planning algorithms is _sampling-based planning_.

Every geometric motion planning algorithm looks pretty much the same once you stare at it hard enough.
They always do roughly the same four steps, in a loop.

1. Sample some random configurations.
   Treat each one of those as a node.
2. Connect the random configurations with small, simple motions.
   Treat each motion as an edge.
3. Throw away all the simple motions that crash into obstacles.
4. Do a graph search on those nodes and edges until you get to a goal.

For most robots, this works great!
The state of the art of geometric planners can find [valid plans in sub-millisecond times](/blog/captree).
In particular, so long as each step is computationally cheap, you can solve a planning problem in no time whatsoever.

Sometimes, however, steps 2 and 3 are really, really hard.
Imagine your robot is a car or a drone: how do we find simple motions between robot configurations?
In the general case, this means you have to solve a differential equation for every single edge in the planning graph, of which there are probably tens of thousands.

People have tried, failed, and occasionally succeeded at planning for robots with these kinds of differential constraints, often by inventing bespoke planners or with clever math tricks.
In the rest of this article, I'll go over a new clever math trick that allows us to solve planning problems for complex, dynamical systems in record time.

## Paving the world flat

Let's start by looking at a car.
As any controls textbook would tell you, cars are hard to plan for because they are _non-holonomic_ systems.
If you give me a car's position and heading $(x_1, y_1, theta_1)$, then ask me for a motion to some new $(x_2, y_2, theta_2)$, we can't just drag the car on the ground to get to its desired position.
Instead, the car will have to follow some [spaghetti path](https://en.wikipedia.org/wiki/Dubins_path) to get to its goal.

<figure class="night-invert">

![A car follows an arbitrary smooth path in the plane.](explain_following.svg)

<figcaption>A car can follow whatever squiggle you want.</figcaption>

</figure>

But let's squint a little harder at the problem.
Suppose I give up on controlling the orientation $theta$, and instead just want the car to get from $(x_1, y_1)$ to $(x_2, y_2)$.
Then I draw an arbitrary squiggle from start to goal.
If the car follows that squiggle, then I can derive $theta$ at any point by looking at the direction of the squiggle.
More precisely, if I have some curve $(x(t), y(t))$, I can derive $theta(t)$ from my curve's derivatives, $(x'(t), y'(t))$.

$$theta(t) = "atan2"(y'(t), x'(t))$$

This may not seem like much, but we've just found a special property of our system, namely, that this car is _differentially flat_.
In loose terms, if a system is differentially flat, we can give up on controlling some of its variables, such as $theta$, and get an easily-controlled holonomic system.
Then we can reconstruct those lost variables from the state of our holonomic system, as we did by computing $theta(t)$ from $x'(t)$ and $y'(t)$.

More precisely, we start with some system whose state vector is $bold(x)$, governed by the constraints below.

$$bold(dot(x)) = f(bold(x)(t), bold(u)(t))$$

This system is flat if there is some other _output state_ $bold(y(t))$, with the following properties:

1. $bold(y(t))$ can computed by some function $xi(bold(x), bold(u), bold(u)' ... bold(u)^((r)) )$ for some derivative order $r$.

2. $bold(x(t))$ and $bold(u(t))$ can be computed by some functions $phi(bold(y), bold(y)' ... bold(y)^((r - 1)))$ and $psi(bold(y), bold(y)' ... bold(y)^((r)))$ for some derivative order $r$.

3. $bold(y)$ is _differentially independent_; that is, there are no differential constraints on $bold(y)$.

In our car example, $bold(x)$ was the original car state $(x, y, theta)$, $bold(y)$ was the car's position $(x, y)$, and $phi(bold(x), bold(x)')$ was $(x, y, "atan2"(y'(t), x'(t)))$.
By giving up on controlling $theta$, $bold(y)$ became differentially independent, so we could draw a path in $bold(y)$, then calculate $theta$ just from the values of $bold(y)$ and $bold(y)'$.

In other words, for any flat system, we can bypass differential constraints by planning in the flat output space $bold(y)$, where we don't have to satisfy any nasty differential constraints, and then just transform our solutions back into $bold(x)$ when we are done planning.

## It's all polynomials

By throwing away differential constraints, we are now solving an easier problem.
Instead of figuring out how to find motions for an arbitrary system, we only need motions for exactly one kind of system, known as an Euler integrator.

In an Euler integrator, the state vector is $bold(y)$ and its first $r - 1$ derivatives, denoted $cal(y) = (bold(y), bold(y)' ... bold(y)^(r - 1))$.
To connect two states $cal(y)_0$ and $cal(y)_1$, we need to find some function $bold(p)(t)$, satisfying all the start and endpoint constraints, for some arrival time $T$.

$$
  bold(p)(0) &= bold(y)_0 &#h(1cm) bold(p)(T) &= bold(y)_1 \
  bold(p)'(0) &= bold(y)'_0 &#h(1cm) bold(p)'(T) &= bold(y)'_1 \
  ⋮ & #h(1cm) &⋮ \
  bold(p)^((r-1))(0) &= bold(y)^((r-1))_0 &#h(1cm) bold(p)^((r-1))(T) &= bold(y)^((r-1))_1
$$

This requirement gives us $2r dot "dim"(bold(y))$ constraints.
However, we can choose whatever function $p$ we want, so we can't just solve for $p$ outright from these constraints.
A good choice of $p$ requires further cleverness.

Applying no cleverness whatsoever, we just reach for the first candidate for $p$ we can think of with exactly $2r dot "dim"(bold(y))$ variables: a list of $"dim"(bold(y))$ polynomials with $2r$ coefficients each.

$$bold(p)(t) = bold(c)_0 + bold(c)_1 t + ... + bold(c)_((2r - 1)) t^(2r-1) $$

Once we've picked a value for $T$, computing the coefficient vectors $bold(c)_k$ becomes just an algebra problem: plug your coefficients into the constraints above, then solve for the values of $bold(c)_k$.

<figure class="night-invert">

![Example steerings between two car planning states and their associated costs.](explain_steering.svg)

<figcaption>

Small $T$ grants faster motions with bigger control efforts.
By minimizing the sum of control effort and time, we get easy-to-execute paths with a reasonable duration.

</figcaption>
</figure>

Now all that's left is finding a value of $T$.
If $T$ is a fixed constant, motions get slower the closer two states are together, which seems wrong.
Worse, if $T$ is small, all our motions will cause the robot to blast through motions at ludicrous accelerations, which is also wrong.
Instead, we really want a $T$ that gives a good tradeoff between traversing from $cal(y)_0$ to $cal(y)_1$ fast and also applying safe controls.
To do so, we can pick the $T$ that minimizes some cost function of both control effort and the time $T$, using the choice below.

$$T^star = op("arg min", limits: #true)_T integral_0^T |bold(y)^((r))(t)|^2 d t + rho T$$

Here, the parameter $rho$ decides how important low acceleration is versus fast motions: bigger $rho$ gets you fast motions, but a really high control effort $bold(y)^((r))(t)$.
You may notice the squared term inside the integral -- this is highly motivated: if you are good at optimiziation, you can find that the above system can be solved for $T^star$ just by solving a polynomial system.
To be exact, for a derivative order $r$, $T^star$ is the minimum of a polynomial of order $2r + 1$; in other words, it's solution to a polynomial $q$ of order $2r$.

### They don't teach this in Algebra II

Finding $T^star$ sounded easy in the last paragraph, but when you get down to the details, it's actually pretty hard, especially if you want to go fast.
From the above definition, we are given some polynomial with order $2r - 1$ and asked to find its minimum.
Taking a derivative, we need to find the zeros of a polynomial $q(t)$ with degree $2r$ where the polynomial crosses from positive to negative.

You may remember from your elementary school abstract algebra classes that polynomials of degree 4 or lower all have closed-form solutions.
This is great for simple, order-2 systems where we can control the robot's acceleration, since the closed form solution is quick to compute and numerically quite accurate.

For higher values of $r$, such when planning for a drone, we are not so lucky.
6th and 8th degree polynomials have no closed form solution, so to find $T^star$, you'll have to start by browsing the Wikipedia page for [root finding algorithms](https://en.wikipedia.org/wiki/Real-root_isolation).

The most typical trick uses some linear algebra.
Since this is a blog post, I'll skate over the details, but here's a quick overview.
Given a polynomial $q$, start by constructing a [special matrix](https://en.wikipedia.org/wiki/Companion_matrix) $C(q)$, called the _companion matrix_, such that $C$'s eigenvalues are exactly the roots of the polynomial.
Then throw $C$ into your favorite linear algebra library's eigenvalue solver.
This has the advantage of being easy to program and numerically stable, but it's also not super fast.

Though I initially tried the eigenvalue method, I found it was way too slow, so I wrote my own root solver.
Suppose you have some function $"CountRoots"(q, t_0, t_1)$ that tells you how many of $q$'s roots lie in the interval $[t_0, t_1)$.
Then you can keep splitting your interval through binary search until the interval is small enough that you can use Newton's method to find the root consistently, using the pseudocode below.

```py
def find_roots(q, t0, t1):
    n = count_roots(q, t0, t1)
    if n == 0:
        return {}

    t = (t0 + t1) / 2

    if n == 1:
        return newton(q, t) # Seed Newton's method at t

    return find_roots(q, t0, t) | find_roots(q, t, t1)
```

It's not obvious how to implement $"CountRoots"$ either, but luckily we have some existing math for that.
Famously, [Descartes' rule of signs](https://en.wikipedia.org/wiki/Descartes's_rule_of_signs) gives us a way to read out an upper bound on the number of positive roots of a polynomial on the interval $[0, oo)$.
With a reparametrization to $t = s div (1 + s)$, we can then use this to count roots on the interval $[0, 1)$, then shift and scale as needed.

For performance, there is one more trick, though it's a little too complex to explain in detail here.
By representing $q$ as a [Bernstein polynomial](https://en.wikipedia.org/wiki/Bernstein_polynomial), we can get a much tighter bound on the number of positive roots in an interval, making the root search about ten times faster than a naive binary search.
If you want to read 20 pages of math about it, I recommend taking a look at a [research paper explaining why the Bernstein basis works](https://inria.hal.science/inria-00071434/file/RR-5149.pdf).
It only requires high school algebra and was a joy to implement.

### Motions at a glance

That was a lot of math, so let's summarize.
Suppose we're planning for a system of order $r$, and we've been given two jets $cal(y)_0$ and $cal(y)_1$.
Now only need to do a few steps to find a good motion between them.

1. Solve for $T^star$, the duration of the motion, by solving a degree-$2r$ polynomial.
2. Set up the constraints below:

   $$
      bold(p)(0) &= bold(y)_0 &#h(0.5cm) bold(p)(T^star) &= bold(y)_1 \
      bold(p)'(0) &= bold(y)'_0 &#h(0.5cm) bold(p)'(T^star) &= bold(y)'_1 \
      ⋮ & #h(1cm) &⋮ \
      bold(p)^((r-1))(0) &= bold(y)^((r-1))_0 &#h(0.5cm) bold(p)^((r-1))(T^star) &= bold(y)^((r-1))_1
   $$

3. Plug $bold(p)(t) = bold(c)_0 + bold(c)_1 t + ... + bold(c)_((2r - 1)) t^(2r-1)$ into the constraints.
4. Solve for $bold(c)_0, bold(c)_1, ... bold(c)_((2r - 1))$.

Once you have the list of coefficients $bold(c)$, you can then read out the value of $bold(p)(t)$ at any time $t$, so you have a parametric solution for a motion between $cal(y)_0$ and $cal(y)_1$.

## Indiscretion in direction

Once you can connect two states with a motion, you are now ready to shove kinodynamic planing problems into a geometric motion planner.
Generic planning libraries, such as [OMPL](https://ompl.kavrakilab.org), support any state space with the ability to connect two configurations, so everything should be good to go.
To use any geometric motion planner, you can just convert your start and goal states $bold(x)_s$ and $bold(x)_g$ into their flat outputs $bold(y)_s$ and $bold(y)_g$, tell the planner to use the polynomials above to connect two configurations, and let it rip!

So you let the planner run until one of two things happen.
If you're only a little bit unlucky, your planner runs forever, stuck in an infinite loop of its own creation.
If you're even less lucky, the planner will happily succeed and then return a path that drives the robot straight into the wall.
_What happened?_

<figure class="night-invert">

![Geometric versus differentially flat planning graphs.](explain_edges.svg)

<figcaption>
  Graphs created by a Euclidean geometric planner and a differentially flat planner.
  Note the ramrod-straight edges in the geometric planner's edges.
</figcaption>

</figure>

The problem is that nearly every geometric motion planner is built on top of a flawed assumption: namely, that motions between nodes are always straight lines.
When we start putting weird motions into geometric planning algorithms, we tend to surface weird and bizarre bugs.

The infinite loop typically comes from code that attempts to expand a tree or graph toward a new node.
The expansion process mistakenly assumes that motions from $cal(y)_0$ to $cal(y)_1$ are monotonic; that is, as you move forward in time along the motion, you always get closer to $cal(y)_1$.

```py
def expand_toward(tree, target):
    L = 0.1
    while True:
        n = tree.nearest(target)
        if n == target:
            break
        motion = find_motion(n, target)
        # clip motion to be no longer than L long
        motion = motion.truncate(L)
        # on next iteration,
        # expect motion.end to become n
        tree.insert(motion.end)
```

Buggy code like the one above assumes that moving along the motion will always bring you closer to its target.
When that isn't true, we instead busy-loop forever, adding duplicate nodes to the tree forever.

<figure class="night-invert">

![Kinodynamically valid paths are distinct when reversed.](explain_reverse.svg)

<figcaption>

A motion from $cal(y)_0$ to $cal(y)_1$ is distinct from the motion from $cal(y)_1$ to $cal(y)_0$.

</figcaption>

</figure>

The other common mistake of geometric planning algorithms is assuming _symmetry_.
In Euclidean space, the motion from from $cal(y)_0$ to $cal(y)_1$ traverses the same space as from $cal(y)_1$ to $cal(y)_0$.
When dynamics constraints apply, however, this is not the case: as seen in the picture above, knowing the edge from $cal(y)_0$ to $cal(y)_1$ is collision-free tells us nothing about its reverse.

```py
def grow_graph(graph, target):
    n = graph.nearest(target)
    graph.insert(target)

    motion = find_motion(n, target)
    if valid(motion):
        # bidirectional edge
        graph.add_edge(n, target)
        graph.add_edge(target, n)
```

To save time, planners assuming validity only check one direction of motion, and not the other, as in the code above.
This leads to incorrect motions being added to the planner's set of valid edges, which then leads to incorrect plans.

While I was preparing the [open source release](https://github.com/ompl/ompl/pull/1472) of differentially flat planning, I bounced into these two issues a lot, until I eventually audited every single geometric planner for these bugs and fixed them.
Luckily, OMPL already exposes a function called `isSymmetric`, so all I had to do was make it so that some planners didn't incorrectly declare themselves as supporting non-symmetric state spaces.

## Let's get parallel

Finding a polynomial solution for motions also comes with another thing for free: once we have found the coefficients $bold(c)$, evaluating the motion $bold(p)(t)$ at some time $t$ is both cheap and branchless.
That branchless makes it trivial to integrate a [single-instruction, multiple-data (SIMD) edge validator](/blog/captree) into your planner.
Once you've been given a motion, you evaluate $bold(p)(t)$ at evenly-spaced times at a tight resolution.
Assemble those times into blocks of 8 time-points, then use a tight loop to evaluate $bold(p)(t)$ in parallel with a SIMD block of times.
Finally, use the output of $bold(p)(t)$ to construct a block of robot configurations, and pass that to your favorite SIMD validator.
That means that the entire edge evaluation process is block-parallel, granting a free constant-factor speedup.

<figure class="night-invert">

![Distributions of motion validation time, sequential versus SIMD.](bench_panda_validators.svg)

<figcaption>
  Distributions of edge checking time when planning for a 7-DoF Panda robot.
  Sequential collision-checking time is shown in gray while parallel time is shown in blue.
  Means are marked with black ticks.
</figcaption>

</figure>

In our benchmarks, the SIMD parallel version gets near-perfect scaling, with a 7.1x speedup over sequential with 8 units of parallelism.
This is pretty surprising: for most SIMD algorithms, the best you can hope for is typically around 4x.
Most of those savings come from collision-free motions, since motions in collision typically have an early-return path as soon as the collision checker can prove any part of the robot is in collision.

## Thinking fast

If you look at the scroll bar on the website, you might find that we're most of the way through this blog post.
That means it's time to do some serious benchmarking.

After I ported all the flat planning code into [OMPL](https://ompl.kavrakilab.org), I decided to take the flat planner for a spin and see how well it compared against typical kinodynamic planning algorithms, such as RRT, SST, and every other combination of 3 letters not already taken by a federal agency.

### A mazing result

The first problem I tried was pretty simple: put a car in a maze and see if it can drive to the end.
Here, the car is the same second order system that we've discussed for the entire article: the car can accelerate forward and change its turning angle, but it can't translate sideways.

<figure>
  <video class="anim-screen night-invert" src="maze_planning_race.mp4" width="800" height="490"
         autoplay muted loop playsinline controls></video>
  <img class="anim-print" src="maze_planning_race_still.png" width="800" height="490"
       alt="Flat motion planning solves a maze problem way faster than kinodynamic RRT">

  <figcaption>A race between differentially flat RRT-connect and kinodynamic RRT.</figcaption>
</figure>

From initial planning results, I was quite surprised at the differentially flat planner's performance.
The flat planner made these problems look like a joke, with millisecond-scale planning times.
The main advantage here is that the differentially flat planner can take advantage of geometric planning algorithms, such as RRT-Connect, which are known to be way faster than not-quite-blindly rolling out random trajectories, as is typical for most of kinodynamic planning.

<figure>
  <video class="anim-screen night-invert" src="maze_shortcut.mp4" width="480" height="530"
         autoplay muted loop playsinline controls></video>
  <img class="anim-print" src="maze_shortcut_still.svg" width="480" height="530"
       alt="The flat maze path after shortcutting, which takes 43 s to run instead of 68 s">
</figure>

However, the flat planner tends to produce garbage paths.
As it turns out, connecting random states often generates bizarre, suboptimal paths.
To fix this, we can take advantage of another trick available only to geometric planners, called _path shortcutting_.
All you have to do is greedily jump across waypoints in your trajectory, then accepting any invalid motions.
This gives a free improvement to path quality for any planner, and in the above example, makes the resulting trajectory 58% shorter.

## Panda world

<figure>
  <img class="anim-screen" src="panda_demo.webp" width="800" height="864"
       alt="A Panda robot swings through a maze of spheres">
  <img class="anim-print" src="panda_demo_still.png" width="800" height="864" alt="">
</figure>

## Droning on and on

<figure>
  <img class="anim-screen" src="quad_flight_order4.webp" width="800" height="576"
       alt="A quadrotor flies through some pillars and a window">
  <img class="anim-print" src="quad_flight_order4_still.png" width="800" height="576" alt="">
</figure>
