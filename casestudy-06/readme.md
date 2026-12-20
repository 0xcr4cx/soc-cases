## Phishing analysis cases study.

### case 01
<img width="500" height="300" alt="image" src="https://github.com/user-attachments/assets/de6cea88-959c-47a1-969e-1d21dcd24998" />

indicators 
1. email : security-alert@micros0ft-support.com
   Look at the domain mail address that is "@micros0ft-support.com" not "@microsoft-support.com".

2. Subject: URGENT: Your Microsoft account will be permanently suspended!
   The keyword "URGENT" has been used to put and sense of urgency in the brain.

3. URL: https://micros0ft-security-verify.com/login 
   Link/URL was given bellow the email so user can use this as shortcut to redirect it self to malicious page,
   so check the redirection using wheregoes and result: https://wheregoes.com/trace/20267970414/

MITRE ATT&CK Mapping:
- Tactic: Initial Access
- Technique: T1566 - Phishing
- Sub-technique: T1566.002 - Spearphishing Link 
