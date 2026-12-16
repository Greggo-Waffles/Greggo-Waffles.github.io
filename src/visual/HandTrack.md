---
layout: base.html
title: Hand Tracking Project 1
--- 
<h1> Jitter Hand Tracking Project</h1>
<p>Tech:</p>
<p>
<ul>
<li>Max 9</li>
</ul>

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
<iframe width="560" height="315" src="https://www.youtube.com/embed/5Pko6X-xV4k" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
<p>
This final image shows the hand tracking working with depth.
</p>
{% image "./src/visual/VisualImages/HandTrack4.png", "Hand Tracking 3" %}
<p>

</p>
<iframe width="560" height="315" src="https://www.youtube.com/embed/NXGsE6q3Iis" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
<p>
Tutorial I used to help set up particle sysyem: <a href="https://www.youtube.com/watch?v=NXGsE6q3Iis">https://www.youtube.com/watch?v=NXGsE6q3Iis</a>
</p>

<p>
<strong>Planned Improvements:</strong>
<ul>
<li>Steadier hand tracking</li>
<li>Calibrate hand tracking</li>
<li>Gesture control for attract and repel</li>
</ul>