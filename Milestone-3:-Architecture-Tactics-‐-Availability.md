# Tactic 1: Heartbeat

#### 1. Checklist for Evaluation:

- [ ] System regularly sends heartbeat signals for the status of core services
- [ ] System detects if a heartbeat signal is missed

#### 2. Tactic:

Heartbeat signals are periodically sent from critical components to make sure that core services are operational and up to date. Such services include the triage service, so that actors can be sure that the queue and other components are up to date, as well as the prescription service and authentication services.

#### 3. Design Manifestation:

The main services that require a heartbeat system are:

- **Triage System:** 

#### 4. Testing Strategy:

***

# Tactic 2: Ping/Echo

#### 1. Checklist for Evaluation:

#### 2. Tactic:

#### 3. Design Manifestation:

#### 4. Testing Strategy:


***

# Tactic 3: Exception Management

#### 1. Checklist for Evaluation:

- [ ] System lets specific actors log in
- [ ] System detects unspecified actors 
- [ ] unspecified actors are unable to log in if they try

#### 2. Tactic:

Exception management is an availability tactic that makes sure the system runs smoothly and stays available despite unexpected input. It catches an invalid input and handles it by throwing an exception, which prevents faulty input from proceeding and avoids system crashes.


#### 3. Design Manifestation:

While logging in the actors need to specify what they are logging in as (doctor, patient, nurse, receptionist), and if they enter something not from the given list the system will throw an exception and not let them log in with those credentials.

#### 4. Testing Strategy:


***

# Tactic 4: Retry

#### 1. Checklist for Evaluation:

#### 2. Tactic:

#### 3. Design Manifestation:

#### 4. Testing Strategy:


***

# Tactic 5: Removal From Service

#### 1. Checklist for Evaluation:

#### 2. Tactic:

#### 3. Design Manifestation:

#### 4. Testing Strategy: