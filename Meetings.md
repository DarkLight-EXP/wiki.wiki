## Collaboration Meetings
* [20220527 - TRIUMF](https://indico.mit.edu/event/423/)

## [Weekly Meeting Minutes with links to Indico page](https://github.com/DarkLight-EXP/wiki/wiki/Minutes-of-Weekly-Meetings-with-links-to-Indico-pages)

## Weekly Meetings with links to videos and transcripts
* [20220616](https://indico.mit.edu/event/446/)
* [20220609](https://indico.mit.edu/event/425/)
* [20220519](https://indico.mit.edu/event/362/)
* [20220512](https://indico.mit.edu/event/361/)
* [20220505](https://indico.mit.edu/event/360/)
* [20220428](https://indico.mit.edu/event/359/)
* [20220421](https://indico.mit.edu/event/358/)
* [20220414](https://indico.mit.edu/event/357/)
* [20220407](https://indico.mit.edu/event/356/)
* [20220331](https://indico.mit.edu/event/355/)
* [20220324](https://indico.mit.edu/event/321/)
* [20220317](https://indico.mit.edu/event/320/)
* [20220310](https://indico.mit.edu/event/319/)
* [20220303](https://indico.mit.edu/event/318/)
* [20220224](https://indico.mit.edu/event/317/)
* [20220217](https://indico.mit.edu/event/316/)
* [20220210](https://indico.mit.edu/event/315/)
* [20220203](https://indico.mit.edu/event/314/)
* [20220127](https://indico.mit.edu/event/313/)
* [20220120](https://indico.mit.edu/event/312/)
* [20220113](https://indico.mit.edu/event/276/)
* [20220106](https://indico.mit.edu/event/275/)
* [20220120](https://indico.mit.edu/event/274/)
* [20220120](https://indico.mit.edu/event/273/)

## [Simulation meeting minutes](https://github.com/DarkLight-EXP/wiki/wiki/Simulation-meeting-minutes)

## Other non-regular meetings
<details>
<summary>Quadrupole meeting, July 6 2022</summary>

Status of beamline simulation? What matters?  
Thomas: lots of important work that isn't just machining. Electrical connections with the right standard, supported on a stand, cables, power supplies, controls, … we need a design review with the beamlines, power supply people, etc. This could happen before or after machining.  
Ernie: is there a basic set of specs? Bore, integrated field length, etc?  
Thomas: Aveen has produced that. We can put together specs in a short requirements document.  
Jan: Harald made a possible design with numbers from TRIUMF (https://indico.mit.edu/event/425/contributions/759/attachments/379/693/DLQuad.pdf). 
Aveen: specs are in Harald's slides.  
Thomas: dunno how much we have to stick with procedure at triumf. Usually we have to produce a requirements document and then do design review (just a quick meeting), get one or two recommendations, and after that we start cutting steel and buying stuff. Could do it in a week.

TODO Aveen and Kate: write a requirements doc for the quads.  
TODO for Kate: schedule a design review meeting with whoever Thomas says are the experts we need.

Thomas: should we re consider permanent magnets? Lots simpler.  
Jan: downside is no way to adjust (practically).  
Thomas: we could have sections we can add or remove.  
Ernie: Halbach array? Aveen: yes.   
Thomas: we have almost no experience with permanent magnets. 
Ernie: has a better idea of what's up, but thinks this is super expensive to make.  
Thomas: yeah but the shape doesn't have to be perfect.  
Ritu: shouldn't we double check that we don't have anything lying around we can use?  
Thomas: yeah and you have a good design for an electromagnet already  
Jan: only need new horseshoes with that design, can keep the coil we already have. 
Jan: can we follow both plans (permament magnet & new electromagnet) and decide later?  
Aveen: could we present both designs at the meeting?  
Thomas: better if we know what we want first.  
Jan: the permanent magnet has a higher risk because we are less familiar with it, and the radiation is a danger.  

TODO Aveen and Kate: check radiation.  

Ernie: these guys make permanent magnets http://www.sabrllc.net/  
Thomas: email them with a sketch from Aveen, the requirements doc, whatever, and that is the design.  
TODO us: contact them  
Jan: if it's cheap great, if it's prohibitively expensive then it's out anyway. Contact them?  
Ernie: it'll depend on material  
Aveen: we need radiation hardness  

Harald: Mainz doesn't have time to produce an electromagnet right now. Needs to be somewhere else.  
Ernie: could potentially make it but needs to talk to Jim before they could commit anything.  
Jan: can it be water cut? Answer: maybe. 

Jan: recycle parts from existing quad?  
Thomas: no spare power supplies, but that would solve other problems.  
Jan: can we send an email with the specs of the power supplies? Then we can see if anyone has one  
Thomas: sure but the best is to buy exactly the same power supply we already have, so we can swap around for repairs etc.  
Jan: OK so send what we have.  
Thomas: can do. The cost is cheap (around 1k) but installation/person-power is the trickier bit  

Harald points out that standard off the shelf permanent magnets with extra stuff added by us may be cheaper. He can try to make a calculation if this is possible.  
Thomas: yes we could really use your expertise here - how does it work?  
Ernie: yeah buy off the shelf and then modify  
Thomas: so you still machine the same shape of the steel but the magnet itself is off the shelf  
Ernie: still talk to the guys at Aster though to see how easy this is.  
Thomas: yeah but that sounds good  

TODO summary in order:
* Aveen and Kate write a requirements doc
* Thomas will email everyone with the specs for the power supplies and the exact one we're currently using.
* Ernie/Aveen/Kate sends the requirements doc and a sketch from Aveen to the folks at the permanent magnet making company for a quote
* Harald puts together a nice little doc of a page or two with the proposed electromagnet design
* In parallel, Kate and Aveen work out a radiation estimate for the permanent magnets to see if they'd survive
* Team agrees on one of the two designs
* Kate schedules a design review meeting with TRIUMF experts
* We get design approved and start manufacturing

Timeline: magnets wanted around March 2023. So we really need to converge this summer.
Decided to hold another meeting same time next week, brief, to check in.

</details>

<details>
<summary>Quadrupole meeting, July 13 2022</summary>


Permanent magnet option: outstanding concerns are cost, radiation robustness. Investigating both is in progress.  

Electromagnet option: what are open points? Are people happy with existing design from harald?   
People are generally happy.  
Notes: field quality is less important than compactness and simplicity  
Another requirement: don’t want magnetic field to leak like crazy from it. 

On the electromagnet, details we would need to resolve: how do we make sure it’s safety compliant and such. Needs to match TRIUMF/Canadian standards. And to make our life simpler, would be good if the pole shape was exactly the same as the magnets we already have so we could just use the same. Can we do that? Harald: no problem, just send the exact shape to him. Thomas: has the as-built drawings and a CAD model, but drawings are easier to send. Safety standards, who’s our magnet guy? Matt Ishida, cc him into discussions with Harald and make sure everything is good. Let Marco know that we want a SMALL amount of Matt’s time.  
Aveen: consideration for the EM quad is that we would probably need 2 of them. Double the power supply, cost, etc. Can you have one defocusing and one defocusing in the same position? Thomas and Harald: yes.  
TODOs for Aveen: make model that would work for 40 MeV, 50 MeV etc without changing strength just by changing downstream quads. Does that work?  
Other TODO: test with two electromagnet quads with the same current - other things get easier.  

Harald showed possibility to make a magnet with off-the-shelf little square magnets on an iron support. Strength comes out good.
More higher multipoles than for a fancier magnet but not bad. Strength adjustable. Thomas: would maybe prefer if pole shapes were round but is OK with square if it’s better. Harald: the good thing is these are super duper cheap so we can just replace them if we trash them. Possible issue is that they are not going to be made to a super consistent quality. Thomas: will they repel too hard? Harald: will have to have a smart, careful mechanical design. And assembly would be also tricky.   
Doug: will this fit with spectrometers at 20 degrees? Harald: yes, for sure. Thomas: not too concerned about the higher order effects.  

<img width="600" alt="Screenshot 2022-07-13 at 12 51 14 PM" src="https://user-images.githubusercontent.com/19651581/179080675-5b28874b-da2d-4f05-b8f5-4ea227ce1c99.png">

Consider this 3 potential solutions at this point? Seems like yes. Somewhat different set of pros and cons.  

Check in a couple of weeks from now.  
</details>