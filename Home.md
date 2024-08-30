
Logic Diagram: 

Analogy for proof of concept:  Falcons are trained at birth to recognise potential prey underground but after many false attempts they learn through failure how and when to identify prey (machine learning). Their sense of sight and flight and altitude is their attack interface and information centre (sniffing interface). Their attack and obtaining of prey as well as classifying prey as either safe or dangerous to attack (analysis and database). 
To incorporate machine learning (ML) into our intrusion detection system (IDS), we can leverage models that are trained on labelled network traffic data to detect anomalies and cyber-attacks. 

We must present our code with a data set with true positives and false positives in analysis. These datasets have labelled traffic that indicates whether each packet is normal or an attack.Popular datasets include CICIDS2017. 
The  present code must be edited to show source ports and destination ports. We have a CSV file and a model File:

- CSV File: Used for training or evaluating the model.
-Model python  File: Used for making predictions once the model is trained. This is the main traffic analysis. 

1. Two separate files have been made where the model is being trained with the data frame.  Machine learning models must learn to distinguish alerts into categories of red alerts (most serious), yellow alerts (possible), green alerts( mild incidents). 

2. Implementing the data output for the actual intrusion detection system to utilise. Machine learning must use its gained knowledge in active packet sniffing and analysis. 

3. Analysis must be altered in GUI with GUI report consisting of green, yellow and red alerts for security analysts; the alerts can also be linked to CVSS databases and links helpful to the analysts. 

4. IF base operations and testing of packet sniffing works, behaviour analytics may further be installed as additional data for the machine learning to distinguish. Behaviour alerts are organised differently (To be discussed). 

6. Testing, tweaking and further testing of  system to be made on different devices. 
