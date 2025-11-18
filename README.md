# TM-and-TE-waves-in-parallel-planes

 PARALLEL-PLATE WAVEGUIDE — DETAILED DESCRIPTION 

## 1. Geometry and Assumptions

•	Two infinite, perfectly conducting (PEC) plates. 

•	Located at 
𝑦 = 0and𝑦 = 𝑑 
 
•	Wave propagates in the +𝑧direction. 

•	Time-harmonic fields: 

![vai](https://github.com/user-attachments/assets/a4397031-7600-478b-9a65-86422304b552)

 
## 2. Maxwell’s Equations in Waveguides 

The key wave equations for electric and magnetic fields: 
∇ 𝐸 + (𝑘	− 𝛽 )𝐸 = 0 ∇ 𝐻 + (𝑘	− 𝛽 )𝐻 = 0 
 
where: 
•	𝑘 = 𝜔√𝜇𝜀is the free-space wavenumber, 

•	𝛽is the propagation constant. 
These are Helmholtz equations in the transverse direction. 

<img width="781" height="367" alt="image" src="https://github.com/user-attachments/assets/966152ae-a0f7-4ac7-a413-3f668b913a78" />

 ## 3. Boundary Conditions (Critical!)
 On a perfect conductor: 
•	Tangential electric field must be zero: 
𝐸 (𝑦 = 0) = 𝐸 (𝑦 = 𝑑) = 0 
 
•	Normal magnetic field must be zero at PEC surface. 
This restricts allowed field patterns. 

<img width="940" height="529" alt="image" src="https://github.com/user-attachments/assets/d77e737a-4a2f-44dc-80bf-e4986d233ba7" />

 
## 4. Three Types of Modes 
Parallel plate waveguide supports: 
1.	TEM mode (both 𝐸 = 0and 𝐻 = 0) 
2.	TE modes (Transverse Electric → 𝐸 = 0) 
3.	TM modes (Transverse Magnetic → 𝐻 = 0) Let us derive each one. 

 <img width="917" height="281" alt="image" src="https://github.com/user-attachments/assets/b3a37eab-af93-477c-896d-f1b4da94328c" />

## 5. TE MODES (Transverse Electric) 
Definition 
𝐸 = 0, 𝐻 ≠ 0 

 <img width="781" height="452" alt="image" src="https://github.com/user-attachments/assets/55514de2-0518-4d57-9111-9d1ff531fe3e" />

 
## 5.1 Solving the Wave Equation for TE 
	∇ 𝐻 + (𝑘	− 𝛽 )𝐻 = 0 
 
Since variation is only along 𝑦: 
𝑑 𝐻
  + 𝑘 𝐻 = 0 
𝑑𝑦
 
where 𝑘	= 𝑘	− 𝛽 is the cuto wavenumber. 
Solution: 
𝐻 (𝑦) = 𝐴cos (𝑘 𝑦) + 𝐵sin (𝑘 𝑦) 

<img width="331" height="281" alt="image" src="https://github.com/user-attachments/assets/ce79b186-e500-42c7-b774-3539be918824" />

 
## 5.2 Boundary Conditions for TE 
At PEC surfaces: 
𝐸   = 0 
 
So: 
1.	At 𝑦 = 0: 
𝑑𝐻
	  (0) = 0 ⇒ 𝐵𝑘	= 0 ⇒ 𝐵 = 0 
𝑑𝑦
 
2.	At 𝑦 = 𝑑: 
𝑑𝐻
  (𝑑) = 0 
𝑑𝑦
−𝐴𝑘 sin (𝑘 𝑑) = 0 
 
For non-zero field 𝐴 ≠ 0: 
𝑘 𝑑 = 𝑚𝜋 
 
Thus: 
𝑚𝜋
	𝑘	=   
𝑑
 
where 
𝑚 = 0,1,2,3 … 
 
But TE	𝟎 is NOT allowed, because it gives no field variation. Hence, 
𝑚 = 1,2,3, … 
  

<img width="781" height="442" alt="image" src="https://github.com/user-attachments/assets/ce771601-b62e-43ca-b454-fb1e1973027e" />

  
## 5.3 TE Mode Field Pattern 
𝑚𝜋𝑦
𝐻 (𝑦) = 𝐻 cos ( ) 
𝑑
 
Other components: 
	𝛽	𝑚𝜋𝑦
	𝐸	= −𝑗   𝐻 cos ( ) 
 
	𝑓 ,	  
  
 <img width="781" height="771" alt="image" src="https://github.com/user-attachments/assets/a491e03a-072e-409f-928d-c56fff4491dc" />
## 5.4 TE Cutoff Frequency
     f_(c,m)^TE=m/(2d√με)

<img width="781" height="381" alt="image" src="https://github.com/user-attachments/assets/7940beb9-d93f-4d56-bbeb-e5e05fc0f86f" />

  
----------------------------------------------- 
##6. TM MODES (Transverse Magnetic)
Definition
H_z=0,E_z≠0

We now solve for E_z.

 <img width="781" height="452" alt="image" src="https://github.com/user-attachments/assets/9c4e2518-e54e-4d29-a4e7-36b41e950730" />


##6.1 Solving the Wave Equation for TM
(d^2 E_z)/(dy^2 )+k_c^2 E_z=0

Solution
E_z=Acos⁡(k_c y)+Bsin⁡(k_c y)
 
<img width="781" height="472" alt="image" src="https://github.com/user-attachments/assets/475c4790-3f81-4d5b-8a2e-2a13d690eac4" />


  
##6.2 Boundary Conditions At PEC plates: 
•	Tangential 𝐸	= 0 
•	From Maxwell equations: 
	𝐸	∝ 𝐸 ⇒ 𝐸 (𝑦 = 0) = 𝐸 (𝑦 = 𝑑) = 0 
 
Thus: 
1.	At 𝑦 = 0: 
𝐸 (0) = 0 ⇒ 𝐴 = 0 
 
2.	At 𝑦 = 𝑑:
    𝐵sin (𝑘 𝑑) = 0 
 
For 𝐵 ≠ 0: 
𝑘 𝑑 = 𝑚𝜋 
𝑚𝜋
	𝑘	=   
𝑑
 
where again: 
𝑚 = 1,2,3, … 
 
 <img width="781" height="446" alt="image" src="https://github.com/user-attachments/assets/700478fb-3d62-423c-922d-b6b14d0a6735" />

## 6.3 TM Field Pattern
𝑚𝜋𝑦
𝐸 (𝑦) = 𝐸 sin ( ) 
𝑑
 
Other fields are derived using Maxwell’s equations: 
	𝜔𝜀	𝑚𝜋𝑦
	𝐻	= −𝑗   𝐸 cos ( ) 
	𝑘	𝑑
	𝐻	= 0 

<img width="781" height="506" alt="image" src="https://github.com/user-attachments/assets/09b2a575-562b-4b80-ac10-96aba158d9de" />

  
## 6.4 TM Cutoff Frequency
Same as TE modes: 
𝑚
	𝑓 ,	  
 
  <img width="458" height="180" alt="image" src="https://github.com/user-attachments/assets/805cfc82-6e7e-4ec7-ac4a-93e49a8e16c8" />



----------------------------------------------- 
## 7. TEM MODE (Transverse Electromagnetic) 
Definition 
𝐸 = 0, 𝐻 = 0 
 
This mode has no cuto	. 

Why does TEM exist here? 

•	Requires at least two conductors → satisfied. 

•	Fields are uniform between plates. 

Field Pattern: 
	𝐸	= constant, 𝐻	= constant 
 
Propagation constant: 
	𝛽 = 𝜔	𝜇𝜀 = 𝑘 
 
Cuto frequency: 
𝑓 = 0 
  
<img width="781" height="439" alt="image" src="https://github.com/user-attachments/assets/8af475c2-9624-4f7c-9986-04702def100c" />
 
  
----------------------------------------------- 
## 8. SUMMARY TABLE (Very Important) 
Mode Condition 	Field Pattern m-values Cuto	 	Exists? 
TEM 	𝐸 = 0, 𝐻 = 0 Uniform 	0 	None 	Yes 
TE	 	𝐸 = 0 	Cosine 	1,2,3… 	𝑚/(2𝑑	𝜇𝜀) Yes 
TM	 	𝐻 = 0 	Sine 	1,2,3… 	Same as TE Yes 
  
----------------------------------------------- 
## 9. Field Diagrams Explanation 

•	TE modes: Magnetic field has maxima at boundaries, electric field is zero at plates. 

•	TM modes: Electric field has maxima at interior, zero at boundaries. 

•	TEM mode: Uniform field lines from top plate to bottom plate. 

  <img width="781" height="652" alt="image" src="https://github.com/user-attachments/assets/b43ecd95-127d-4b5f-8e5c-136552afec53" />

  
----------------------------------------------- 
## 10. Propagation Constant Summary 
𝑚𝜋
	𝛽 =	𝑘	− (	) 
𝑑
 
Propagation occurs only if: 
𝑚𝜋
𝑘 >   
𝑑
 
or frequency: 
	𝑓 > 𝑓 ,	 
 
Below cuto → evanescent (decaying) mode. 
  
 <img width="781" height="439" alt="image" src="https://github.com/user-attachments/assets/4d021fff-e686-4e0f-9364-c68e3a0b66fc" />

