# EMT Training Flowchart

This flowchart outlines the progression for a First Responder in Training, including the steps for training modules, exams, remedial paths, and designation.

```mermaid
graph TD
    A[OVAL: START: First Responder In Training (I.)] --> B(RECTANGLE: Training Modules: M1 -> T1 -> M2 -> T2 -> M3);
    B --> C{DIAMOND: Decision: Exam Probation 102 (With Remedial)};

    C -- Pass (or Remedial) --> D(RECTANGLE: EMT Training (II.A) - After Medical Scenarios Full Day);

    D --> E[OVAL: Designation: Eclaireur Acc. en Mission];

    E --> F{DIAMOND: Decision: Official EMT Exam (HQ) (With Remedial)};

    F -- Pass (or Remedial) --> G[OFF-PAGE CONNECTOR: Continue to Slide 2];

    subgraph Remedial Path (Fail Exam Probation 102)
        C -- Fail Exam --> C1(RECTANGLE: Add 3 weeks of skills practice);
        C1 --> C2(RECTANGLE: Remedial);
        C2 -- Fail Remedial --> C3[OVAL: Conseil Decides: Leaves 102 / Stays FR On Probation];
    end

    subgraph Remedial Path (Fail Official EMT Exam)
        F -- Fail Exam --> F1(RECTANGLE: Add 4 weeks of training);
        F1 --> F2(RECTANGLE: Remedial);
        F2 -- Fail Remedial --> F3[OVAL: Conseil Decides: Leaves 102 / Stays FR and repeats EMT Training section];
    end
```

---

**Legend:**  
- **Oval:** Start/End Points & Decisions by Conseil  
- **Rectangle:** Training Modules & Remedial Actions  
- **Diamond:** Decision/Exam Points  
- **Off-Page Connector:** Indicates flow continues on another diagram/slide
