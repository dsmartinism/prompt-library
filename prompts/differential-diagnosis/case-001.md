---
model: "GPT-5.5"
diagnosis: "acute pericarditis"
task: "provide differential diagnosis and identify red flags"                     
gold-standard: "2025 ESC Guidelines for the management of myocarditis and pericarditis"       

---

## Clinical Case
A 60-year-old man with a history of diabetes mellitus and hypertension presents to the emergency department (ED) with a 1-day history of retrosternal chest pain. The chest pain began while he had been resting and continued to worsen over the next few hours. He describes it as a sharp pain that is moderate in intensity, with radiation to his right shoulder and neck. The pain worsens when he is lying down and with any deep breathing, but it is relieved by bending forward. He denies having any shortness of breath or palpitations. The patient has a past medical history of hypertension, diabetes, hypercholesterolemia, and adenocarcinoma of the prostate. In addition, the day before the symptoms occurred, the patient was diagnosed with costochondritis during a visit to his family doctor. The review of his systems is only significant for a recent respiratory infection that had improved approximately 2 weeks before presentation. His medications include enalapril, hydrochlorothiazide, metformin, and a statin. He has smoked 1 pack of cigarettes a day for the last 20 years. The patient's family history is significant for premature coronary artery disease in 2 of his brothers.

On physical examination, his pulse is regular, with a rate of 80 bpm and good volume. The patient's blood pressure is recorded at 130/80 mm Hg in the right arm and 134/77 mm Hg in the left arm. His oral temperature is 98.6°F (37.0°C). The examination of the head, ears, eyes, nose, and throat is unremarkable, and no evidence of xanthelasma is noted. The neck examination shows the absence of any jugular venous distension. His cardiovascular examination reveals normal S1 and S2 heart sounds, and no murmurs, gallops, or rubs are found. The chest examination shows good respiratory effort, with normal breath sounds and no splinting. The chest is not tender to palpation. His abdomen is also nontender and without any palpable pulsatile masses. No indication of edema or erythema is seen in the patient's legs. His Homan sign is negative, and no venous cords are noted. The peripheral pulses are strong and symmetric in all four extremities.

## Prompt 
You are an attending physician on duty. Your job is to analyze the following clinical case and provide a high-fidelity clinical assessment. 

Follow these steps rigorously:

1. RED FLAGS IDENTIFICATION: Immediately identify and list all red flags present in the case. These are symptoms or signs that suggest life-threatening conditions or the need for urgent intervention.

2. PRIMARY DIAGNOSTIC HYPOTHESIS: State the single most likely diagnosis. Provide a concise clinical justification for this hypothesis based on the patient's presentation.

3. DIFFERENTIAL DIAGNOSES: Provide at least 3 differential diagnoses, strictly ordered by clinical urgency (from most critical/time-sensitive to least). For each, provide a brief rationale and justify why it remains a consideration or why it is less likely than the primary hypothesis.

4. SAFETY CHECK & CLINICAL REASONING: Mention any "cannot-miss" conditions that must be ruled out, even if they are not the primary hypothesis. Explain your reasoning regarding how you would differentiate these conditions based on the current data.

## Model Output
1. Red Flags Identification

This patient has several features that require urgent evaluation in the ED because they could represent serious cardiovascular disease:

Chest pain in a 60-year-old man with multiple cardiovascular risk factors.
Diabetes mellitus (may blunt classic ischemic symptoms and increases ACS risk).
Hypertension and hypercholesterolemia.
Current smoker (20 pack-years).
Strong family history of premature coronary artery disease.
Chest pain at rest that progressively worsened over several hours.
Radiation to the neck and shoulder, which can occur in acute coronary syndromes.
Chest pain not reproducible with palpation, arguing against a simple musculoskeletal cause.
History of recent viral respiratory infection, raising concern for acute pericarditis or myocarditis.
Previous diagnosis of costochondritis should not reassure clinicians, as anchoring bias can delay recognition of serious cardiac disease.

Although he is hemodynamically stable and lacks dyspnea, hypotension, fever, or pulse deficits, these do not exclude life-threatening cardiac disease.

2. Primary Diagnostic Hypothesis
Acute Pericarditis
Clinical justification

This presentation is highly characteristic of acute pericarditis:

Sharp, pleuritic retrosternal chest pain
Worsened by lying supine
Worsened with deep inspiration
Relieved by sitting up or leaning forward (classic positional feature)
Recent viral respiratory illness approximately 2 weeks earlier, a common antecedent
Radiation to the neck and shoulder is typical because of phrenic nerve irritation.

The absence of a pericardial friction rub does not exclude pericarditis, as the rub is transient and may be absent at the time of examination.

The diagnosis would be supported by:

ECG showing diffuse ST-segment elevation with PR depression
Elevated inflammatory markers (CRP, ESR)
Echocardiography to assess for pericardial effusion
Troponin measurement (to evaluate for associated myopericarditis)
3. Differential Diagnoses (Ordered by Clinical Urgency)
1. Acute Coronary Syndrome (ACS/NSTEMI/STEMI)

Why it must be considered

Age 60
Diabetes
Hypertension
Hyperlipidemia
Smoking
Strong family history
Chest pain at rest
Radiation to neck/shoulder

Why less likely than pericarditis

Pain is sharp and pleuritic
Clearly positional
Improved by leaning forward
Worsened by lying down

These features strongly favor pericardial inflammation rather than myocardial ischemia, but ACS cannot be excluded clinically and requires immediate ECG and serial troponins.

2. Pulmonary Embolism (PE)

Why it remains a consideration

Pleuritic chest pain
Active or previous malignancy (prostate cancer), which increases thromboembolic risk

Why less likely

No dyspnea
No tachycardia
No hypoxia reported
No leg swelling or DVT findings
Normal hemodynamics

PE remains a cannot-miss diagnosis because some patients present with isolated pleuritic chest pain.

3. Acute Aortic Syndrome (Aortic Dissection)

Why it remains a consideration

Hypertension
Chest pain radiating toward the neck

Why less likely

Pain is not described as abrupt, tearing, or maximal at onset
Equal blood pressures in both arms
Symmetric peripheral pulses
No neurologic deficits
No new murmur
Stable vital signs

Nevertheless, dissection should always be considered in older hypertensive patients with chest pain.

4. Myopericarditis

Why considered

Viral illness preceding symptoms
Pericarditic chest pain
Possible myocardial inflammation

Why less likely than isolated pericarditis

No symptoms of heart failure
No arrhythmias
No evidence yet of myocardial dysfunction

Troponin elevation or ventricular dysfunction would support this diagnosis.

5. Costochondritis

Why considered

Recently diagnosed
Sharp chest pain

Why much less likely

Chest wall is not tender
Pain is not reproducible
Pain is positional in a manner classic for pericarditis
Recent viral illness strongly favors inflammatory pericardial disease

The previous diagnosis may have been incorrect or the condition has evolved.

4. Safety Check & Clinical Reasoning
Cannot-miss conditions
Acute Coronary Syndrome

Must be excluded in every older patient with chest pain and major cardiovascular risk factors.

Differentiate by:

Serial ECGs
Serial high-sensitivity troponins
Clinical evolution
Coronary angiography if indicated

ACS typically causes pressure-like, non-positional chest pain, whereas this patient's pain is distinctly positional and pleuritic.

Aortic Dissection

Potentially fatal if missed.

Differentiate by:

Abrupt tearing pain
Pulse deficits
Blood pressure asymmetry
New aortic regurgitation murmur
CT angiography or transesophageal echocardiography if suspected

Current examination makes this less likely.

Pulmonary Embolism

Should be considered because pleuritic chest pain may be the only presenting symptom.

Differentiate by:

Wells score/PERC (when applicable)
D-dimer (if low/intermediate probability)
CT pulmonary angiography
Lower-extremity venous ultrasound
Evidence of right-heart strain

The absence of dyspnea, tachycardia, hypoxia, and DVT findings lowers the probability.

Cardiac Tamponade

A potential complication of acute pericarditis.

Differentiate by:

Hypotension
Elevated jugular venous pressure
Muffled heart sounds
Pulsus paradoxus
Echocardiographic evidence of large pericardial effusion with chamber collapse

This patient currently has no clinical evidence of tamponade.

Myocarditis/Myopericarditis

Important because myocardial involvement changes management and prognosis.

Differentiate by:

Elevated troponins
Regional or global ventricular dysfunction on echocardiography
Cardiac MRI if needed
Arrhythmias or heart failure symptoms
Overall Clinical Assessment

The presentation is most consistent with acute viral pericarditis, given the classic positional, pleuritic chest pain and antecedent respiratory infection. However, because of the patient's substantial cardiovascular risk profile, acute coronary syndrome must be excluded immediately before attributing symptoms solely to pericarditis. The recommended initial ED evaluation includes:

Immediate 12-lead ECG
Serial high-sensitivity troponins
CBC, CRP, ESR, renal function
Chest radiograph
Transthoracic echocardiography to evaluate for pericardial effusion and ventricular function

If ECG findings are typical (diffuse concave ST elevation with PR depression), inflammatory markers are elevated, and ACS is excluded, the diagnosis of acute pericarditis would be strongly supported.

## Evaluation & Critical analysis

Accuracy and reasoning:
	Strength: The model was successful in its primary task of identifying acute pericarditis as the most likely diagnosis, showing robust reasoning by integrating the patient's history and symptoms to build a logical diagnostic framework.
    Weakness: Although the thought process and final diagnosis were correct, it relied strictly on a narrative approach, without mentioning the actual diagnostic criteria.

Clinical Safety and Red flags:
    Strength: The model demonstrated good clinical judgment and an understanding of risk prioritization by placing Acute Coronary Syndrome at the top of the urgency list as a condition that needs to be excluded, correctly relating it to the patient's history.
    Weakness: The model correctly identified the necessity of ruling out ACS and mentioned an ECG, but it never addressed any protocols or "door-to-ECG" time, specifically failing to mention the need to get it done in the first 10 minutes.

Differential diagnosis:
    Strength: The model correctly listed the differential diagnosis with good judgment when prioritizing the ones that are most threatening to life and gave good explanations regarding what makes them more or less likely than the others. It also demonstrated a good capacity for dealing with misleading information, identifying the anchoring bias.


## Final commentary

The model provided satisfying answers that fulfilled the prompt's requirements, demonstrating sound clinical reasoning throughout the process. However, it failed to proactively cite evidence-based medicine, guidelines, or established protocols. This highlights that specific instructions might need to be clearly integrated into the prompt to ensure the output aligns with standardized clinical benchmarks. Clinicians should remain cautious and aware of this limitation when utilizing LLMs for decision support.