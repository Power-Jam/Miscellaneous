# 🥪 Sandwich Maker 5000 - Project Plan
## Building Trust in Solar Energy in Rural South Africa

## 1. Project Overview

### 1.1. What is our current idea?
The Sandwich Maker is an interactive, portable educational system developed in Hagenberg, Austria, with the goal of supporting the adoption of solar energy in rural communities in South Africa.

The project addresses an important challenge in the energy transition: **building understanding, confidence, and trust in solar-powered electricity systems.** For communities considering a transition to a solar-powered grid, understanding how electricity is generated, stored, distributed, and used can help people make informed decisions about their energy future.

The Sandwich Maker provides a hands-on experience that introduces the fundamentals of electricity and solar energy through physical interaction and digital guidance. By allowing community members to experiment with simplified electrical systems, the project aims to make unfamiliar technology more understandable and approachable.

The system consists of a portable suitcase with two main sections and a separate docking station. The bottom section contains the electronics and a magnetic interaction surface, while the upper section contains a touchscreen with educational software. Magnetic components allow users to interact with simplified electrical configurations, while the touchscreen explains what happens and why.

The docking station incorporates a solar panel to demonstrate how sunlight can be converted into electrical energy and used to charge the system.

Ultimately, the Sandwich Maker aims to serve as a **bridge between solar technology and the community**, supporting conversations about the benefits, practical considerations, and reliability of a potential community-wide solar grid.

### 1.2. How did we get to the main idea?
Before we came to the final conclusion of the idea we wanted to work on. The team created a few ideas before, pitched all the ideas and creating a final outcome. The following 3 ideas were presented:
- An idea where the magnets are being put in and connecting with the system, which creates an interaction with the software.
- A tablet kind of idea where everything is connected together into 1 device. When the system is delivered the idea is to give them a DIY and let them build the system on their own.

## 2. Project Objectives

The primary objective is to support rural South African communities in developing the knowledge and confidence needed to evaluate a potential transition to solar-powered electricity.

The project has the following objectives:

- **Build understanding:** Explain the basic principles of electricity and solar energy in an accessible, practical way.
- **Build trust:** Make solar technology tangible, transparent, and easier to understand through direct interaction.
- **Encourage participation:** Give community members an opportunity to explore the technology and ask questions.
- **Demonstrate benefits:** Illustrate how solar energy can generate electricity, how batteries can store energy, and how electricity can supply everyday needs.
- **Address concerns:** Provide opportunities to discuss reliability, maintenance, costs, safety, and energy availability.
- **Support informed decisions:** Help communities understand both the possibilities and limitations of a solar-powered grid.
- **Promote local ownership:** Encourage dialogue about community involvement, responsibilities, and long-term operation.
- **Demonstrate sustainability:** Use a solar-powered docking station to illustrate renewable energy in practice.

The project is intended to complement community engagement and technical planning, not replace them. Trust must be earned through transparent communication, local participation, and a reliable energy solution.

## 3. Target Audience and Context

The primary target audience consists of residents of rural communities in South Africa who may be unfamiliar with solar-powered electricity systems or have concerns about their implementation.

The system should be accessible to people with different levels of technical knowledge, literacy, language proficiency, and experience with electricity.

The design should therefore prioritize:

- Simple, visual explanations.
- Practical demonstrations rather than technical lectures.
- Familiar examples from everyday life.
- Opportunities for questions and discussion.
- Locally relevant languages and examples.
- Respect for existing community knowledge, concerns, and decision-making processes.

The Sandwich Maker should not assume that communities are opposed to solar energy. Instead, it should provide a neutral and welcoming way to explore the technology, understand its implications, and discuss whether it meets local needs.

## 4. System Architecture

The Sandwich Maker consists of three main components.

### 4.1. Bottom Section - Interactive Electrical System

The bottom section contains the electronics and a magnetic surface where users can place and rearrange magnetic components.

These components represent simplified parts of an electrical system, such as solar panels, batteries, electrical connections, and household appliances.

**Key features:**
- Houses the electronic circuitry and control hardware.
- Provides a physical surface for arranging magnetic components.
- Enables users to explore simplified electrical configurations.
- Demonstrates how components interact within an electrical system.
- Provides a connection between physical interactions and the touchscreen software.

**Development tasks:**
- Define the educational scenarios and required components.
- Select suitable electronic components and a controller.
- Design the magnetic attachment and detection mechanism.
- Develop demonstrations that illustrate energy generation, storage, and consumption.
- Ensure the system is robust and suitable for repeated community demonstrations.

**Expected outcome:** A physical interface that allows users to experiment with the basic building blocks of a solar-powered electrical system.

### 4.2. Upper Section - Touchscreen and Educational Software

The upper section contains a touchscreen running simple, interactive educational software.

The software guides users through activities and explains the results of their physical interactions.

**Key features:**
- Uses visual explanations to introduce electrical concepts.
- Provides step-by-step guidance through interactive demonstrations.
- Explains how solar panels, batteries, and appliances work together.
- Shows the consequences of changing the system configuration.
- Encourages users to explore questions and compare scenarios.
- Communicates in accessible language, with locally appropriate translations where feasible.

**Potential educational activities:**

1. **Where does electricity come from?** Explore how sunlight can be converted into electricity.
2. **How does a solar panel power a home?** Connect a simulated solar source to an electrical load.
3. **What happens when the sun goes down?** Explore the role of batteries in storing energy.
4. **What can electricity power?** Investigate how different appliances consume different amounts of energy.
5. **What happens when demand increases?** Explore the relationship between energy production, storage, and consumption.
6. **How can a community share electricity?** Explore a simplified model of multiple homes connected to a shared energy system.

These activities should use realistic examples without implying that the simplified model fully represents the complexity of a real electricity grid.

**Expected outcome:** An accessible digital learning experience that helps community members connect the physical demonstration to the practical use of solar energy.

### 4.3. Docking Station - Solar-Powered Charging

The docking station contains a solar panel and provides a designated place to store and charge the suitcase.

In addition to its practical function, it offers a real-world demonstration of solar energy.

**Key features:**
- Uses a solar panel to generate electricity.
- Charges the suitcase's battery through an appropriate charging system.
- Demonstrates the relationship between sunlight and energy generation.
- Provides a convenient storage and charging location.
- Illustrates the practical application of renewable energy.

**Development tasks:**
- Estimate the system's energy consumption.
- Determine battery capacity and operating-time requirements.
- Select a suitable solar panel and charging controller.
- Integrate appropriate battery protection and power management.
- Test charging performance under different sunlight conditions.
- Develop a simple explanation of the charging process for demonstrations.

**Expected outcome:** A functioning charging solution that reinforces the project's educational message through a visible, practical example.

### 4.4. Possible Electrical Solution

The electrical solution should support the Sandwich Maker's educational purpose while remaining reliable, safe, portable, and easy to maintain. The following components are possible solutions that can be investigated during the prototyping phase.

#### Magnetic Keys - NFC Reading

The magnetic keys represent different components of a simplified solar-powered electrical system, such as solar panels, batteries, electrical connections, and household appliances.

- **Technology:** Near-field communication (NFC).
- **Interaction:** Each key contains an NFC tag with a unique identifier. When a user places the key on or into a designated reading element, an NFC reader detects the tag.
- **Processing:** A microcontroller processes the detected identifier and determines which component the user has selected.
- **Software integration:** The microcontroller sends the detected component information to the touchscreen software, which updates the visual representation of the electrical system.
- **Educational application:** Users can combine different components to explore how electricity is generated, stored, distributed, and consumed.

NFC provides a potential way to identify individual keys without requiring each key to contain its own power source. However, the reading distance is limited, and the design must ensure that the tags and readers are positioned correctly. If keys need to be detected at multiple positions simultaneously, each position may require its own reader or another identification method.

#### Touchscreen - User Interface

The touchscreen provides the main digital interface for the educational experience.

- **Technology:** A touchscreen connected to a suitable computing platform, such as a single-board computer or embedded system.
- **Interaction:** Users navigate educational activities, view instructions, and explore the effects of their physical interactions.
- **Processing:** The software receives component information from the microcontroller and updates the displayed electrical configuration.
- **Feedback:** The interface explains what happens when components are connected and provides visual feedback about the resulting system.
- **Educational application:** Users can explore scenarios such as powering a light with solar energy, storing energy in a battery, or supplying electricity to multiple households.

The software should use simple visualizations, clear instructions, and locally relevant examples. It should also distinguish between simplified educational models and the behaviour of a real solar-powered electricity grid. The software should support the designs created in Lleida to continue the project as scheduled.

#### Battery - Portable Power Supply

A rechargeable battery supplies power to the electronic components, allowing the Sandwich Maker to operate independently of a permanent power connection.

- **Technology:** A rechargeable battery selected according to the power requirements of the touchscreen, microcontroller, NFC readers, and other electronics.
- **Power management:** Suitable charging and protection electronics regulate charging and help protect against overcharging, excessive discharge, overcurrent, and short circuits.
- **Charging:** The battery is charged through the docking station, which incorporates a solar panel and an appropriate charging controller.
- **Portability:** The battery enables the suitcase to be used in rural community locations where a reliable mains electricity connection may not be available.
- **Monitoring:** Where practical, the system can display the remaining battery level and indicate when charging is required.

The battery capacity should be determined by measuring the expected power consumption and defining the required operating time per charge. The solar panel and charging electronics must be sized to meet these requirements under realistic sunlight conditions.

#### Microcontroller - Hardware Coordination

A microcontroller coordinates the physical interaction system and communicates with the touchscreen software.

- Reads the identifiers detected by the NFC readers.
- Determines which magnetic keys have been placed on the interaction surface.
- Sends component information to the computing platform.
- Monitors relevant hardware states where required.
- Provides a clear communication interface between the physical components and the software.

A suitable microcontroller should be selected based on the number of NFC readers, communication interfaces, processing requirements, and available power. Currently the consideration is between a Raspberry PI 5 and ESP32. But at the moment a Raspberry PI 5 should be efficiënt enough for our solution.

#### Solar Docking Station - Charging System

The docking station demonstrates the practical use of solar energy while providing a charging solution for the suitcase.

- A solar panel converts sunlight into electrical energy.
- A suitable solar charge controller regulates the energy supplied to the battery.
- Battery protection circuitry helps maintain safe charging conditions.
- A docking connector provides a reliable electrical connection between the station and the suitcase.

The system should be designed so that the solar panel charges the battery through the appropriate control electronics rather than connecting the panel directly to the battery. Charging performance should be tested under different lighting conditions to establish realistic expectations for operating time and recharge time.

#### Overall System Interaction

The proposed system follows this sequence:

1. The user places a magnetic key on or into a designated interaction point.
2. The NFC reader detects the key's identifier.
3. The microcontroller processes the identifier and communicates it to the touchscreen software.
4. The software updates the visual representation of the electrical system.
5. The touchscreen explains the result and guides the user through the next step.
6. The battery powers the system during operation and can be recharged through the solar-powered docking station.

This architecture separates the physical interaction, hardware coordination, educational software, and power supply into manageable components. Each subsystem can therefore be prototyped and tested independently before the complete system is integrated.

Before creating the final system, it's good to experiment with the provided hardware to test what works and do not work to make sure the current version is alligning with official part.


## 5. Community Engagement Strategy

The Sandwich Maker should be used as part of a broader community engagement process rather than as a standalone sales or persuasion tool.

The goal is to help residents understand the technology, express their concerns, and participate in discussions about the proposed energy system.

### Phase 1 - Listen and Understand

Before demonstrating the technology, engage community members in conversations about their current experiences with electricity and their expectations for a potential solar grid.

Topics may include:
- Current access to electricity and common challenges.
- The importance of reliable energy for homes, education, healthcare, and local businesses.
- Concerns about costs, maintenance, reliability, and responsibility.
- Existing knowledge and perceptions of solar energy.
- Community priorities and expectations.

**Outcome:** A clearer understanding of local needs and concerns that can inform the demonstration.

### Phase 2 - Demonstrate and Explore

Introduce the Sandwich Maker and allow participants to interact with the physical components.

Rather than presenting a one-way explanation, invite participants to build simple configurations, predict what will happen, and observe the results.

**Outcome:** Participants gain practical experience and an opportunity to explore how solar electricity systems work.

### Phase 3 - Connect the Demonstration to Everyday Life

Use familiar scenarios to explain how solar-powered electricity could support daily activities.

Examples include:
- Lighting homes after sunset.
- Charging mobile phones.
- Powering selected household appliances.
- Supporting schools, community facilities, and local businesses.
- Storing energy for periods when sunlight is unavailable.

Explain that the feasibility of each application depends on the actual system design, available energy, storage capacity, costs, and local requirements.

**Outcome:** Participants can relate the technology to potential benefits and practical limitations in their own community.

### Phase 4 - Address Questions and Concerns

Provide space for open discussion. Questions should be welcomed, including concerns about whether the system will work reliably and who will be responsible for maintaining it.

Where possible, provide clear answers about:
- Expected operating performance.
- Battery storage and nighttime electricity.
- Maintenance and repair arrangements.
- Costs, tariffs, and payment responsibilities.
- Ownership and governance of the proposed system.
- What happens during equipment failures or periods of low sunlight.

Do not promise benefits or performance levels that have not been verified for the proposed grid.

**Outcome:** Participants have a clearer understanding of the opportunities, trade-offs, and unanswered questions.

### Phase 5 - Support Informed Community Decisions

The final objective is not simply to convince residents to accept solar technology. It is to help them make an informed decision about whether the proposed solution meets their needs.

This requires opportunities for continued discussion, transparent information about the actual project, and meaningful community involvement in decisions affecting residents.

**Outcome:** A stronger foundation for informed participation, community confidence, and potential adoption of the solar-powered grid.

## 6. Functional Requirements

| ID | Requirement | Priority |
|---|---|---|
| FR-01 | The system must explain the fundamentals of electricity. | Must have |
| FR-02 | Users must be able to interact with magnetic components. | Must have |
| FR-03 | The touchscreen must guide users through educational activities. | Must have |
| FR-04 | The system must demonstrate the basic principles of solar energy generation. | Must have |
| FR-05 | The system must explain the role of batteries in energy storage. | Must have |
| FR-06 | The software must provide feedback based on user interactions. | Must have |
| FR-07 | The system must demonstrate simplified examples of electricity consumption and distribution. | Must have |
| FR-08 | The suitcase must be portable and securely closable. | Must have |
| FR-09 | The docking station must support solar-powered charging. | Must have |
| FR-10 | The system should use clear visuals and accessible language. | Should have |
| FR-11 | The content should reflect relevant local needs and everyday scenarios. | Should have |
| FR-12 | The system should support additional languages where feasible. | Should have |
| FR-13 | The demonstration should encourage questions and two-way discussion. | Should have |

## 7. Project Work Packages

### WP1 - Community Research and Requirements
- Identify the intended users and relevant community context.
- Research local energy needs and concerns.
- Define the learning objectives and demonstration scenarios.
- Identify language, accessibility, and usability requirements.
- Define the system's technical constraints.

**Deliverable:** Community-informed requirements specification.

### WP2 - Educational Concept and Interaction Design
- Develop a narrative for the demonstration.
- Design magnetic components representing key parts of an electrical system.
- Create visual explanations of solar generation, storage, and consumption.
- Design activities that encourage experimentation and discussion.
- Review the content for clarity, realism, and cultural appropriateness.

**Deliverable:** Educational concept, activity descriptions, and interaction design.

### WP3 - Hardware Development
- Select the controller, sensors, and electronic components.
- Develop the magnetic interaction interface.
- Implement the hardware needed for the educational demonstrations.
- Build and test the hardware prototype.

**Deliverable:** Functional interactive hardware prototype.

### WP4 - Software Development
- Design the touchscreen interface.
- Implement educational activities and visual feedback.
- Integrate hardware communication.
- Add locally relevant examples and language support where feasible.
- Test the software with representative users.

**Deliverable:** Functional educational software prototype.

### WP5 - Suitcase and Docking Station
- Design the suitcase layout and component mounting.
- Integrate the touchscreen and electronics.
- Select the battery, solar panel, and charging electronics.
- Develop the docking mechanism.
- Test portability, durability, and charging performance.

**Deliverable:** Portable, integrated prototype with solar-powered charging.

### WP6 - Community Testing and Evaluation
- Conduct demonstrations with representative participants.
- Observe usability and engagement.
- Assess understanding of key electrical concepts before and after the activities.
- Gather feedback about clarity, trust, concerns, and perceived relevance.
- Improve the prototype based on findings.

**Deliverable:** Evaluation report and prioritized improvements.

### WP7 - Finalization and Handover
- Resolve high-priority issues.
- Finalize the educational content.
- Prepare operating and maintenance instructions.
- Document technical limitations and safety measures.
- Prepare a demonstration suitable for community engagement.

**Deliverable:** Final prototype, documentation, and demonstration plan.

## 8. Project Timeline and Milestones

The following phases provide a proposed development sequence. Exact dates should be assigned according to the available project duration.

| Phase | Activities | Milestone |
|---|---|---|
| 1. Research | Community context, needs, and requirements | M1: Requirements approved |
| 2. Concept | Educational scenarios and interaction design | M2: Demonstration concept validated |
| 3. Prototyping | Hardware and software experiments | M3: Core interactions functional |
| 4. Development | Complete the hardware, software, and enclosure | M4: Integrated prototype available |
| 5. Solar integration | Docking station and charging system | M5: Solar charging demonstrated |
| 6. Community evaluation | Usability testing and feedback collection | M6: Evaluation completed |
| 7. Finalization | Improvements, documentation, and handover | M7: Project completed |

## 9. Evaluation and Success Criteria

The project should be evaluated on both technical functionality and its contribution to community understanding.

### Technical Success
- The magnetic interface responds reliably to user interactions.
- The touchscreen and hardware communicate correctly.
- Educational activities function as intended.
- The suitcase can be transported and operated safely.
- The docking station charges the system under suitable conditions.

### Educational Success
- Participants demonstrate improved understanding of basic electricity concepts.
- Participants can explain the roles of solar panels and batteries.
- Participants can identify at least some practical benefits and limitations of solar electricity.
- Participants can connect the demonstration to familiar household or community applications.

### Community Engagement Success
- Participants feel comfortable asking questions and expressing concerns.
- Feedback shows that the demonstration is understandable and relevant.
- Misconceptions and unanswered questions are documented rather than ignored.
- Participants understand that the real system's costs, performance, and responsibilities require transparent explanation.

### Trust and Adoption Readiness
Trust should not be measured simply by whether participants agree to a solar grid. A more meaningful evaluation considers whether participants feel informed, listened to, and able to participate in decisions.

Potential indicators include:
- Perceived clarity and transparency.
- Confidence in understanding how the system works.
- Whether concerns have been addressed satisfactorily.
- Understanding of costs, maintenance, ownership, and reliability.
- Willingness to participate in further discussions.

## 10. Risks and Mitigation

| Risk | Potential Impact | Mitigation |
|---|---|---|
| The technology feels unfamiliar or intimidating. | Low engagement or understanding. | Use hands-on demonstrations and familiar examples. |
| The demonstration oversimplifies a real solar grid. | Unrealistic expectations. | Clearly distinguish educational models from real-world systems. |
| Language or literacy barriers limit participation. | Some residents may be excluded. | Use visuals, demonstrations, accessible language, and local translations. |
| Concerns about costs or reliability remain unresolved. | Reduced confidence in the proposed project. | Provide transparent, project-specific information and follow-up discussions. |
| Community members feel pressured to agree. | Reduced trust and participation. | Encourage open discussion and respect the community's right to decide. |
| Solar charging is insufficient. | Limited operating time for the demonstration. | Estimate energy requirements and test the charging system early. |
| The device fails during a demonstration. | Reduced confidence in the technology. | Test thoroughly and prepare a backup demonstration plan. |
| The system is not maintained after deployment. | Reduced long-term usefulness. | Document maintenance needs and establish clear responsibility for upkeep. |

## 11. Expected Deliverables

At the end of the project, the team should deliver:

- [ ] A portable suitcase containing the interactive electrical system.
- [ ] A magnetic interface for hands-on exploration.
- [ ] A touchscreen with accessible educational activities.
- [ ] Demonstrations of solar generation, energy storage, and consumption.
- [ ] A docking station with solar-powered charging.
- [ ] Educational scenarios relevant to rural community energy needs.
- [ ] A tested prototype suitable for community demonstrations.
- [ ] A community engagement and demonstration guide.
- [ ] Technical documentation and operating instructions.
- [ ] An evaluation report covering usability, learning, and participant feedback.

## 12. Definition of Done

The project is considered complete when:

1. The device reliably demonstrates fundamental electrical concepts.
2. Users can explore simplified solar-powered electrical configurations.
3. The touchscreen provides clear, accessible explanations and feedback.
4. The suitcase is portable, robust, and safe to operate.
5. The docking station demonstrates solar-powered charging.
6. The educational activities connect solar technology to practical community needs.
7. The demonstration makes room for questions, concerns, and informed discussion.
8. The team has evaluated the prototype and documented improvements.
9. The final system and supporting materials are ready for use in community engagement activities.

## 13. Long-Term Vision

The Sandwich Maker is intended to be more than a demonstration device. It is a practical tool for making solar technology understandable and supporting meaningful dialogue between communities and the people responsible for implementing energy infrastructure.

By combining hands-on experimentation, accessible explanations, and community participation, the project aims to help residents evaluate the potential of a solar-powered grid with greater knowledge and confidence.

**The ultimate goal is not to manufacture acceptance, but to create the conditions for informed trust: a community that understands the technology, has had its concerns heard, and can make an informed decision about its energy future.**