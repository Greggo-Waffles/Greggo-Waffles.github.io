---
layout: base.html
title: Hand Tracking Project 1
--- 
<h1> Jitter Hand Tracking Project.</h1>
<p>Tech:</p>
<p>
<ul>
<li>Max 9</li>
</ul>
</p>
<p>
This project was just me exploring the new Jitter computer vision library. It uses the hand tracking in the new Jitter 
package to interact with a Jitter particle system.
</p>
<p>
I used a tutorial to get the Jitter partical system. However, because it was designed for use with a mouse, 
I had to modify it to work with the new Jitter library. The first two images show the enviromet befor I got deph set up.
If I moved my hand off-screen, it would lose tracking. What I found interesing was it would go from chaos to setteling. 
When it settled, it would have wisps of particles that reminded me of the patterns iron filings make in magnetic fields.
</p>
{% image "./src/visual/VisualImages/HandTrack1.png", "Hand Tracking 1" %}
{% image "./src/visual/VisualImages/HandTrack3.png", "Hand Tracking 2" %}
<p>
This final image shows the hand tracking working with depth.
</p>
{% image "./src/visual/VisualImages/HandTrack4.png", "Hand Tracking 3" %}