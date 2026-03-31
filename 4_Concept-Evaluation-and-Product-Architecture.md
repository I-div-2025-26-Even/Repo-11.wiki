## Concept Evaluation (Pugh Chart)

<table>
<tr>
<th>Design Objectives</th>
<th>Weights</th>
<th>Design 1</th>
<th>Design 2</th>
<th>Design 3</th>
<th>Design 4 (Datum)</th>
</tr>

<tr>
<td>Safety</td>
<td align="center">9</td>
<td align="center">+</td>
<td align="center">--</td>
<td align="center">0</td>
<td align="center">datum</td>
</tr>

<tr>
<td>Ease of use</td>
<td align="center">7</td>
<td align="center">-</td>
<td align="center">-</td>
<td align="center">+</td>
<td align="center">datum</td>
</tr>

<tr>
<td>Portability</td>
<td align="center">5</td>
<td align="center">-</td>
<td align="center">-</td>
<td align="center">0</td>
<td align="center">datum</td>
</tr>

<tr>
<td>Use of standard parts</td>
<td align="center">6</td>
<td align="center">+</td>
<td align="center">0</td>
<td align="center">0</td>
<td align="center">datum</td>
</tr>

<tr>
<td>Cost</td>
<td align="center">6</td>
<td align="center">-</td>
<td align="center">-</td>
<td align="center">--</td>
<td align="center">datum</td>
</tr>

<tr>
<td><b>Score (+)</b></td>
<td></td>
<td align="center">15</td>
<td align="center">0</td>
<td align="center">7</td>
<td></td>
</tr>

<tr>
<td><b>Score (-)</b></td>
<td></td>
<td align="center">19</td>
<td align="center">36</td>
<td align="center">12</td>
<td></td>
</tr>

<tr>
<td><b>Total</b></td>
<td></td>
<td align="center">-4</td>
<td align="center">-36</td>
<td align="center">-5</td>
<td align="center">0</td>
</tr>

</table>


## 4.1 Selected design

<img width="815" height="547" alt="Screenshot 2026-03-31 230014" src="https://github.com/user-attachments/assets/f43f904e-c770-4169-bc32-c4005401864d" />



## 4.3 PRODUCT ARCHITECTURE
## 4.4 FUNCTION CLUSTERING
<img width="1536" height="1024" alt="ChatGPT Image Mar 23, 2026, 03_20_29 PM" src="https://github.com/user-attachments/assets/7b676446-2843-4102-aabd-7b3df4423151" />
## Activity 2.2 : Subsystem List

<table>
<tr>
<th>Sl. No.</th>
<th>Subsystem</th>
</tr>

<tr><td>1</td><td>Accept the inputs</td></tr>
<tr><td>2</td><td>Performing Mixing</td></tr>
<tr><td>3</td><td>Power subsystem</td></tr>
<tr><td>4</td><td>Output subsystem</td></tr>

</table>

---

## Activity 3 : Interaction Details

### Subsystem 1

<table>
<tr>
<th></th>
<th>Subsystem 2</th>
<th>Subsystem 3</th>
<th>Subsystem 4</th>
</tr>

<tr>
<td><b>Spatial</b></td>
<td align="center">Yes</td>
<td align="center">Yes</td>
<td align="center">Yes</td>
</tr>

<tr>
<td><b>Data</b></td>
<td align="center">Yes</td>
<td align="center">No</td>
<td align="center">No</td>
</tr>

<tr>
<td><b>Material</b></td>
<td align="center">Yes</td>
<td align="center">No</td>
<td align="center">No</td>
</tr>

</table>

---

### Subsystem 2

<table>
<tr>
<th></th>
<th>Subsystem 1</th>
<th>Subsystem 3</th>
<th>Subsystem 4</th>
</tr>

<tr>
<td><b>Spatial</b></td>
<td align="center">Yes</td>
<td align="center">Yes</td>
<td align="center">Yes</td>
</tr>

<tr>
<td><b>Data</b></td>
<td align="center">Yes</td>
<td align="center">No</td>
<td align="center">No</td>
</tr>

<tr>
<td><b>Material</b></td>
<td align="center">Yes</td>
<td align="center">No</td>
<td align="center">Yes</td>
</tr>

</table>

---

### Subsystem 3

<table>
<tr>
<th></th>
<th>Subsystem 1</th>
<th>Subsystem 2</th>
<th>Subsystem 4</th>
</tr>

<tr>
<td><b>Spatial</b></td>
<td align="center">Yes</td>
<td align="center">Yes</td>
<td align="center">No</td>
</tr>

<tr>
<td><b>Data</b></td>
<td align="center">No</td>
<td align="center">No</td>
<td align="center">No</td>
</tr>

<tr>
<td><b>Material</b></td>
<td align="center">No</td>
<td align="center">No</td>
<td align="center">No</td>
</tr>

</table>

---

### Subsystem 4

<table>
<tr>
<th></th>
<th>Subsystem 1</th>
<th>Subsystem 2</th>
<th>Subsystem 3</th>
</tr>

<tr>
<td><b>Spatial</b></td>
<td align="center">Yes</td>
<td align="center">Yes</td>
<td align="center">No</td>
</tr>

<tr>
<td><b>Data</b></td>
<td align="center">No</td>
<td align="center">No</td>
<td align="center">No</td>
</tr>

<tr>
<td><b>Material</b></td>
<td align="center">No</td>
<td align="center">Yes</td>
<td align="center">No</td>
</tr>

</table>

---

## Interpretation of Interaction

- **Subsystem 1 (Input)** interacts strongly with Subsystem 2 and 3 in terms of spatial and material flow.  
- **Subsystem 2 (Mixing)** has the highest interaction with other subsystems.  
- **Subsystem 3 (Power)** mainly provides energy and has minimal data/material interaction.  
- **Subsystem 4 (Output)** interacts mainly for material flow and final product collection.  

---

## Conclusion

The interaction matrix shows that the **mixing subsystem is the core unit**, while input and output subsystems handle material flow, and the power subsystem supports the system operation. This ensures a well-coordinated and efficient product architecture.
