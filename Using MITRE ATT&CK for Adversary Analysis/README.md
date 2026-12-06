# SOC-1: MITRE ATT&CK Navigator – Threat Actor Analysis

## Objective

To use MITRE ATT&CK Navigator to map observed TTPs, compare them with known threat groups (APT28 and APT41), and identify overlapping techniques and detection gaps.

## Tools Used

- Ubuntu
- Firefox
- MITRE ATT&CK Navigator

## Steps Performed

### 1. Access MITRE ATT&CK Navigator

- Accessed the Ubuntu machine.
- Opened Firefox and visited `http://localhost:4200`.
- Created a new layer using the Enterprise ATT&CK Matrix.
- Renamed the layer to `MyTTPs`.
- Set the platform filter to **Windows**.

### 2. Map Observed TTPs

- Selected the observed techniques in the Navigator.
- Configured the scoring gradient.
- Assigned a score of `1` to the selected techniques.

### 3. Add Threat Actor Layers

Created separate layers for two threat groups:

**APT28**
- Created a new Enterprise layer named `APT28`.
- Set the platform to Windows.
- Searched for APT28 under Threat Groups.
- Selected its associated techniques.
- Assigned a score of `2`.

**APT41**
- Created another Enterprise layer named `APT41`.
- Set the platform to Windows.
- Selected APT41 under Threat Groups.
- Assigned a score of `3`.

### 4. Compare Observed TTPs with APT28

- Created a combined layer using the expression:

a + b

- `a` represents the `MyTTPs` layer.
- `b` represents the `APT28` layer.
- Applied the MyTTPs scoring gradient.
- Changed the overlap color to purple.

The purple-highlighted techniques showed overlaps between the observed TTPs and APT28.

### 5. Compare Observed TTPs with APT41

- Created another combined layer using:

a + c

- `a` represents the `MyTTPs` layer.
- `c` represents the `APT41` layer.
- Set the platform to Windows.
- Changed the overlap color to purple.

The results showed more overlapping techniques with APT41 than with APT28.

## Findings

- Observed TTPs were mapped using MITRE ATT&CK Navigator.
- APT28 and APT41 techniques were compared with the observed activity.
- More overlapping techniques were found with APT41.
- Detection gaps were identified in:
  - Privilege Escalation
  - Credential Access
  - Discovery

## Conclusion

In this lab, I used MITRE ATT&CK Navigator to map observed TTPs and compare them with APT28 and APT41. The analysis showed a stronger overlap with APT41, making it a more likely match for the observed activity. I also identified detection gaps that need further investigation and improved monitoring.
