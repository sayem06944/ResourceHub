Physical Verification ensures that the designed layout correctly represents the circuit schematic and follows the manufacturing requirements of the semiconductor foundry.

Physical verification is the process of checking whether a completed IC layout is electrically correct and physically suitable for manufacturing.
It helps identify design errors before the layout is sent to the semiconductor foundry.
Design Rule Check (DRC) verifies whether the layout follows the geometric and manufacturing rules specified by the foundry.
DRC checks include minimum spacing, minimum width, enclosure, overlap, and other physical restrictions.
A DRC violation indicates that one or more layout structures do not satisfy the required manufacturing rules.
Layout Versus Schematic (LVS) compares the electrical connections and device structures in the physical layout against the original circuit schematic.
LVS identifies problems such as missing devices, extra devices, incorrect connections, and mismatched component parameters.
Electrical Rule Check (ERC) examines the electrical correctness of the design by identifying issues such as floating terminals, improper connections, and other electrical rule violations. DRC focuses on physical geometry, LVS focuses on schematic-to-layout consistency, and ERC focuses on electrical correctness. A layout must pass the required physical verification checks before it can proceed toward final design approval and manufacturing.
