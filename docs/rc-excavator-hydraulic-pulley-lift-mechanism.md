# RC-Excavator Hydraulic Pulley Lifting Mechanism

## Technical Background

In this project our task was to create a gripper for the Savonia RC excavator that moves vertically. The parameters were for the gripper to move between 200 – 500 mm, the entire device to weigh less than 300 g, to incorporate rope into the mechanism and use more than one material to make the device. 
After coming up with 20 concepts for the mechanism, we selected one concept that utilized a hydraulic cylinder as an actuator for a multi-wheel pulley system.

A pulley is a simple device that works by reducing the amount of force required to lift an object by distributing it evenly along multiple rope segments. The vertical displacement gripper operates by the same principle. It multiplies the distance moved by a small actuator by the number of rope segmemts in the pulley system. This works because energy must always be conserved. 

		W = F * d	

Ideally, by the stroke of a hydraulic cylinder x mm actuating a pulley system with n rope segments, we would attain a vertical displacement of d = n * x.

<figure markdown="span">
  ![sketch](assets/Picture7.png){ width="300" }
  <figcaption>Force distribution in a pulley system</figcaption>
</figure>

## Manufacturing and Assembly

I used mainly 3D printing to make the parts, as PLA plastic was lightweight enough to meet the weight limit. In addition, an aluminum rod was used so that our project would include two different materials as required. 

<figure markdown="span">
  ![sketch](assets/Picture1.jpg){ width="300" }
  <figcaption>Parts to be printed in Ultimaker slicer program</figcaption>
</figure>

The system has two side plates with 13 pullies in total. A rope is fixed at the top of the right plate, routed back and forth between the pulleys on both plates in a zigzag pattern, and finally connected to the gripper. A hydraulic cylinder is mounted behind the plates and acts as the only source of motion. 

For assembly, parts were fitted using tight 0.1–0.2 mm tolerances and joined with M3/M4 fasteners. The PLA parts were quite fragile to work with, and many part iterations broke under load. So, we experimented with multiple quick repair methods like hot glue and sanding. In hindsight, we should have based the thickness of our parts on strength calculations; taking into consideration the forces and moments acting on the pulleys before designing.

## Functionality

When the cylinder extends, it increases the distance between the two plates. As a result, every segment of rope running between the plates becomes longer. The aluminum rod goes through a sliding bearing inside the bearing hive on top of the right side, making movement of the plates easier.

Because the rope passes multiple times between the plates, these small lengths increase altogether. This creates a motion multiplication effect, where 24 mm cylinder stroke produces over 200 mm movement at the gripper after structural losses.

<video controls width="100%">
  <source src="docs/assets/Media1.mp4" type="video/mp4">
</video>

## Problems we encountered and their solutions

**Rope selection**

Different kinds of rope and wire that we tested presented different challenges. Monofilament fishing line stretched when pulled apart, thus losing energy and leading to less precise force transfer. Moreover, it resisted bending, which paired poorly with our small radius pulleys and resulted in the line moving out of the pulley grooves. 

We then tried polyester rope, however, static friction caused by the contact between the rope and the pulley surface necessitated high forces to initiate pulley motion. 

Solution: Knitting yarn —  strong and flexible enough for small-radius pulleys, although still suffered deformation.

**Mechanical losses**

Since our mechanism depended upon the hydraulic force being transmitted as precisely as possible, we had to ensure that moving parts were fastened tightly and could not otherwise bend or rotate thus causing the system to lose efficiency. This includes preventing frictional losses by applying oil lubricant between the bearing and aluminium rod. 

Solution: A linear bearing was used to slide the plate, minimizing frictional and bending losses.

<figure markdown="span">
  ![sketch](assets/Picture8.jpg){ width="300" }
  ![sketch](assets/Picture9.jpg){ width="300" }
  <figcaption>Visible rope deformation</figcaption>
</figure>

## Outcomes

1.	We achieved a displacement of 210 mm using only the lifting mechanism, while the excavator boom was stationary.
2.	The gripper was made of two different materials, aluminium and PLA plastic.
3.	The whole gripper weighed 307 g including all parts of the pulley elevator mechanism, gripper arms, hydraulic cylinders, hydraulic hoses and rope.

