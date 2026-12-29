# Mechanical Log Splitter
<div class="grid cards" markdown>

   **Idea Creation**
   
The task was to design and build a log splitter that would be tested on real wood and it had to be manually driven.

This was a group project worked on by five students including myself. We each came up with several designs, using already
completed ones from the internet as inspiration. 
The final design we chose was inspired by the Logosol Log Splitter.

</div>

<figure markdown="span">
  ![sketch](docs/assets/Picture1.png){ width="500" }
  
  <figcaption>One of the first sketches</figcaption>
</figure>

<div class="grid cards" markdown>

   **Technical Calculations**
   
We obtained a value for amount of force required to split a spruce log of diameter 30 cm using the Janka wood hardness chart and a general log splitter tonnage rating table (logsplitterplans.com),
117,679.8 N.

To calculate the energy required to completely split a 30 cm long log,

Work done = force x distance
117,679.8 x 30/100 = 35303.9 J.

Using the mechanical energy (ME) formula and a speed estimate (25 m/s) we can get how much the striking weight needs to weigh to produce a force large enough to split the wood.

ME = 1/2*m*v^2+m*g*h
½ x m x 25^2+m*9.81*915/1000 = 35303.9 J

Total mass = 109.8 kg

Divide this by 10 (example of number of strikes).
This gives us 10.9 kg for the striking weight.

We can also use the conservation of momentum formula to find the mass.
m1v1+m2v2 = v2'(m1+m2)

We are looking for m1 and we have m2 (mass of cutting edge and slider), v2 = 0 m/s, v1 = 30 m/s and v2 final = 25 m/s.

m1 = (2*25)/(30-25) = 10 kg

</div>

<div class="grid cards" markdown>

   **Demand List**
   
All parts apart from the fasteners and wooden planks were made of S355JR structural steel, sourced from the manufacturing lab.

| Component                                       | Dimensions                                                      | 
|-------------------------------------------------|-----------------------------------------------------------------|
| Floor                                           | 1250 (length) x 250 (width) x 8 (depth)                         |  
| Cutting edge assembly (2 side plates)           | 100 (length) x 160 (width) x 5 (depth)                          |    
| Cutting edge assembly (top plate)               | 44 (length) x 160 (width) x 5 (depth)                           |    
| Rod 1                                           | 1000 (length) x 20 diameter (width)                             |
| Slider                                          | 50 (length) x 210 (width) x 70 (depth) x 3 (wall thickness)     |
| Rod 2                                           | 800 (length) x 43 diameter (width) x 1.5 (wall thickness)       |
| 2 hexagon nuts                                  | ISO 4034 M20 x 17 (length) grade C, tensile strength 8.8        |
| Striking weight assembly (3 cylinders)          | 130 (length) x 70 diameter (width)                              |
| Striking weight assembly (2 hexagon head bolts) | ISO 4016 M12 x 120 (length) grade C, tensile strength 8.8       |
| 2 support planks                                | 580 (length) x 45 (width) x 45 (depth)                          |
| 4 hexagon head flange wood screws               | DIN 6928 ST8 x 32 – C 8 (screw diameter) x 32 (length), grade C |
| 4 plain washers                                 | ISO 7089 Grade A M12                                            |

<figure markdown="span">
  ![3d model](docs/assets/Picture4.png){ width="500" }
  
  <figcaption>3D model of Log Splitter design</figcaption>
</figure>
</div>

<div class="grid cards" markdown>

   **Manufacturing Processes**

<figure markdown="span">
  ![original assembly](docs/assets/Picture2.png){ width="500" }
  
  <figcaption>Initial assembly drawing</figcaption>
</figure>
<figure markdown="span">
  ![final assembly](docs/assets/Picture3.png){ width="500" }
  
  <figcaption>Final assembly drawing to match the availability of scrap steel in the lab </figcaption>
</figure>
   
Using a plasma cutter, we cut all the 5 mm sheets, a semiautomatic bandsaw was used to cut the tubes and cylinders, manual threading, a head drill press machine for drilling 20 mm diameter holes and a lathe for milling deeper holes and chamfering the hammer. 

Manufacturing was completed in 4- 4 hour sessions in the laboratory, including making edits to the technical drawings as instructed by lecturers and lab technicians.

Parts, sub-assemblies and the assembly models and technical drawings were stored in Koulutus PDM which allowed different team members to access and edit any of the above.
</div>

<div class="grid cards" markdown>

<div class="grid cards" markdown>

   **Problems we encountered and their solutions**
   
The first steel piece we selected to make rod 1 was too hard, therefore difficult to machine to create threads so we selected a different rod that was machinable. During testing of the wood splitter, the slider began to bend due to tensile stress caused by the striking weight being brought down with force repeatedly. We overcame this by adding washers into the cavity in the slider to support it from below.

<figure markdown="span">
  ![Bent slider](docs/assets/Picture6.png){ width="500" }
  
  <figcaption>Deformed slider due to forces greater than the yield strength of the metal</figcaption>
</figure>
</div>

<div class="grid cards" markdown>


   **Learning Reflections**
   
 During testing of the wood splitter, the slider began to bend due to tensile stress caused by the striking weight being brought down with force repeatedly. For future considerations, the tensile strength of parts carrying heavy loads should be accounted for.
</div>
