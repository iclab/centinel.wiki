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

* **China**:
   * **censorship**: *high risk* government is likely to actively try to stop/perturb censorship measurement. The Great Firewall (GFW) is already difficult to measure because a) they use RSTs for blocking and b) they retain some state from previous connections so it can be difficult to tell whether a specific request was supposed to be blocked or not. The GFW also uses DPI, so if they can identify our protocol and they are willing to pay the cost of blocking whoever we fate share with (no one now?), then they can block us
   * **surveillance**: *moderate risk* the government is actively opposed to censorship measurement, but their strategy seems to be targeted at high profile people rather than "needle in the haystack" analysis of the GFW logs.
   * **experimenters**: *low risk* the government goes to some length to block censorship, but they don't seem to care enough to infiltrate organizations. We are more likely to have a careless collaborator than an infiltrator.

* [**Pakistan**](https://opennet.net/research/profiles/pakistan)
   * **censorship**: *low to moderate risk* censorship seems to vary by ISP
   * **surveillance**: *low risk* the government seems to have the ability to surveil users, but they generally don't seem to care if people measure Internet censorship.
   * **experimenters**: *low to no risk*

### Centinel Threat Model
This will definitely change, so feel free to edit this.

* _complexity theory bounds_: using complexity theory, we can bound our censor in terms of some theoretical limit of space or computation

