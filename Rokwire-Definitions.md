<p align="center">
  <img width="55%" height="55%" src="https://github.com/rokwire/rokwire-community/blob/master/Media%20Assets/Rokwire-diagram.png"><BR>
  There are also building blocks within the App side of Rokwire. These provide functionality to multiple talents.  Identified app building blocks are: Authentication, logging, notification
</p>

Details of Building Block properties is discussed in [What is a building block](https://github.com/rokwire/rokwire-community/wiki/What-is-a-Building-Block%3F)?

A review of Building Blocks, Capabilities, and Talents is discussed in [How does Rokwire work](https://github.com/rokwire/rokwire-community/wiki/How-does-Rokwire-work%3F)?

## Terms and Deifnitions
Service:  We will avoid using the term “Service” throughout this document because it means different things to different people and tends to confuse the issue.

Capability:  are components that are built in the Rokwire system to provide users with some new ability (e.g. Housing and meal selection, Engineering Open House event and promotions, Sport news feeds for athletic events on campus, ...), leveraging the provided building blocks in order to simplify the creation of that ability.  Capabilities will typically be provided by 3rd parties for very specific instance/community needs. Each Capability has a version for tracking changes. Each capability includes at least one Talent.

Capabilities are built up from collections of building blocks, so most building blocks have to interoperate with other building blocks. Wherever that is true, it is important that the interfaces to a building block are published and reasonably stable. Additional code and business logic specific to the capability are also included.  Capabilities do not have to be open source.

Rokwire Platform: The union of Building Blocks and API interfaces to them allowing for 3rd party Capabilities to more easily be created, deployed, integrated, navigated, and leveraged by broad user communities.  This encompasses the app and the backend code and infrastructure.  

Talent: A talent is the interface and code on the users device that a person interacts with.  Talents are what are enabled or disabled with the app based on what is known about the person.  Talents should be independent of each other.  (They may have 2 instantiations - native compiled code, and/or a web-based talent). The web based talent allows immediate release of the capability, whereas the native Flutter based UI will have to wait for the next app release thru an app store. A Talent maps to one and only one capability.  Multiple interfaces (i.e voice, API, web) may be available.

Infrastructure Adaptive Layer: Adaptive layer between the platform Building Blocks implementations, Capabilities, and the underlying Infrastructure where the platform is deployed.  This will be the layer where most customization between Rokwire instances occurs across organizations.  This translates to site specific back end implementations. (i.e. Cloud services, databases, security services).