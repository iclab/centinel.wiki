## Threat Model

In order to determine what security properties are necessary, we need to define a threat model. To do this, we are going to list a variety of example threats and coalesce these examples into the threat model for our system.

### Who are we defending against?

 * censors
    * How do we ensure that the censor can't interfere with our measurements?
    * The only potentially harm here is bad measurements
 * surveillance apparatus
    * How do we ensure that the surveillance apparatus can't identify our vantage points?
    * How do we ensure that the surveillance apparatus can't show that the vantage point is measuring censorship? (this is subtly different from the previous point because we are slightly relaxing the problem and letting the surveillance apparatus potentially identify the user, but we prevent them from being able to prove anything)
    * The potential harm here is harm to users, i.e. getting disappeared.
 * experimenters (willfully or not)
    * How do we ensure that collaborators don't allow the censor to perturb their measurements? (we answer this with default measurement primitives that are robust to censorship)
    * How do we ensure that collaborators don't allow the surveillance apparatus to identify users? (Maker should prevent most careless problems here, but if the experiment collaborates with the surveillance apparatus, (i.e. send GET requests for a page owned by the surviellance people), there is very little we can do here.)

### Example Attacks/ Censors
I don't have a great grasp of how governments view censorship measurements, so what I have written below is probably wrong. Hopefully the technical elements are correct, but please update the political and technical elements as needed.

Also, is there an updated site that has info about the capabilities of different censors? I know that the ONI is over, but are their measurements recent enough to be applicable?

* China:
   * _political_: government will actively try to stop censorship measurement. If easy technical solutions are available, i.e. block a single URL, then the censor will do it and otherwise they may knock on doors
   * _technical_: censor uses DPI across all streams and does DNS response injection (regex based) and TCP RST injection. If we get big enough and our protocol is identifiable, they have the resources to block us.
* Pakistan:
   * _political_: government doesn't care if users measure censorship
   * _technical_: government uses ad-hoc approach, but effective approach to censorship. If they wanted to block the system, they could block the entire site. I don't remember what technical approaches they use for censorship.

### Centinel Threat Model
This will definitely change, so feel free to edit this.

* _complexity theory bounds_: using complexity theory, we can bound our censor in terms of some theoretical limit of space or computation

