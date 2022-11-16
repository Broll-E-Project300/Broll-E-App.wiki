# The results are in....almost

<img src="https://cdn.pixabay.com/photo/2019/10/19/18/26/business-4561935_960_720.jpg"/>

So far in the BROLL-E journey, we had managed to narrow down what tools we believed were best for our needs, however, a hard decision was still needed in key areas before development could begin.

## First things first

### We've an app for that
We needed an app, something to focus all key functionalty around, something that the user could experience and interface with, but we had so far been unsure as to what tools were best to produce this. 

We opted to develop the same, simple QR code reader in both Android studio and Xamarin so we could understand better the pitfalls of either. The results were in. While we managed to have two, usable and working android apps built in both platforms, after reviewing the process involved and the verbosity of the code, the team made a final decision. 

<img src="https://cdn.pixabay.com/photo/2013/07/13/10/11/qr-code-156717_960_720.png" width="200"/>

After much discussion and cosideration, we decided Android studio, with it's more lightweight and Android-native functionality, was the best option for our needs. After all, this was a tool we are currently using weekly in college, and all these factors led to this decision.

## It's in the cloud
One more key area we were still struggling to make a final decision on, was what cloud technology and database to use. We had liked the idea of AWS and Azure plus, we knew we had access to both as students of the university. However, give the shere similarity in the products plus the vast randge of services offered under both, making a decision was tough. While we had worked with AWS, none of us felt the level of development involved with it was within the scope of this project. We all had first hand experience as to how AWS, as powerful as it is, can be a notorious time sink should anything go awry. 

Azure on the other hand, seemed like an excellent option. It appeared much more user friendly, the UI was consitent, plus it provided everything we needed out of the box, or so we thought. 

As previously mentioned, one key feature we required, was that of scalable authentication of users. For this, we had read and researched Active Directoryunder Azure. However, when investigating this, it was discovered this particular feature was heavily restricted under our global accounts with the University, it instead, having a master federated user, leaving the conifguration of Active Directory unavailable to us, the uninitiated. 
We were at a loss once more. 
 
<img src="https://cdn.pixabay.com/photo/2015/05/25/05/27/network-782707_960_720.png" width="200"/>

Something drastic was needed. We knew what we needed to create our product, but we needed an infrastructure so intutive and functional out of the box, that we could focus on the product first, rather than concern ourselves with external infrastructure. 

The answer? Firebase. We discussed the options available and everyone agreed that, for our purposes, Google's firebase was an off the shelf solution giving us everything we needed. Furthermore, as it's a google product, just like Android itsel, it integrates almost seamlessly with Android studio. A win-win all round. 

Development is a Go-Go. 

