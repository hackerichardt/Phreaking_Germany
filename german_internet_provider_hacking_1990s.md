# German Internet Provider Hacking: Free Flatrate Access in the Late 1990s

## Executive Summary

During the late 1990s, as Germany transitioned from state-controlled telecommunications to a competitive market, resourceful hackers and technically-savvy users developed various methods to obtain free internet access from providers like T-Online, Freenet, Arcor, and others. This period, roughly 1996-2000, represented a unique window of opportunity where billing systems, authentication mechanisms, and network infrastructure had vulnerabilities that could be exploited for free unlimited internet access.

## Historical Context: German Telecommunications Liberalization

### Pre-1996: Monopoly Era

**Deutsche Bundespost Telekom** controlled all German telecommunications until 1996:
- **Complete Monopoly**: State-owned, no competition
- **BTX/Bildschirmtext**: Pre-interval online service, charged per minute/page
- **Datex-J**: German version of Minitel, limited adoption
- **Expensive Access**: Per-minute billing made internet access costly

### 1996-1998: Liberalization Begins

**Key Changes**:
- **Market Opening**: Competition allowed in telecommunications market
- **New Providers**: Arcor, Freenet, and others entered market
- **Pricing Pressure**: Competition drove down prices
- **Service Innovation**: New billing models and service packages

### 1998-2000: Internet Boom

**Market Dynamics**:
- **Internet Explosion**: Massive growth in home internet adoption
- **Flatrate Experiments**: Providers testing unlimited access models
- **Billing System Complexity**: New systems with potential vulnerabilities
- **Technical Transition**: Analog to digital infrastructure changes

## Major German Internet Providers (1996-2000)

### T-Online (Deutsche Telekom)

**Market Position**:
- **Dominant Provider**: Former monopoly, largest market share
- **Infrastructure**: Extensive telephone network advantage
- **Services**: T-Online classic, early DSL experiments
- **Billing**: Per-minute and early flatrate models

**Technical Characteristics**:
- **T-Online Classic**: BTX-based system with internet gateway
- **0190 Numbers**: Premium-rate access numbers
- **Authentication**: Username/password systems
- **Network**: Extensive modem pool infrastructure

### Freenet

**Market Position**:
- **Early Competitor**: One of first alternative providers
- **Business Model**: Advertising-supported and premium services
- **Target Market**: Cost-conscious consumers
- **Innovation**: Early flatrate experiments

**Technical Characteristics**:
- **Modem Pools**: Distributed access numbers
- **Authentication**: Simple username/password
- **Billing**: Per-minute and experimental flatrate
- **Infrastructure**: Limited but expanding network

### Arcor

**Market Position**:
- **Major Competitor**: Second-largest after Telekom
- **Infrastructure**: Own network investments
- **Services**: Dial-up, early DSL, phone services
- **Business Focus**: Both consumer and business markets

**Technical Characteristics**:
- **Network Independence**: Not dependent on Telekom infrastructure
- **Advanced Services**: Early adopter of new technologies
- **Billing Systems**: Complex multi-service billing
- **Authentication**: Sophisticated user management

## Vulnerability Categories and Exploitation Methods

### 1. Authentication System Vulnerabilities

#### Username/Password Weaknesses

**Common Vulnerabilities**:
- **Default Passwords**: Providers using simple default credentials
- **Weak Authentication**: Simple username/password combinations
- **Shared Credentials**: Multiple users sharing accounts
- **Password Reuse**: Same credentials across multiple services

**Exploitation Techniques**:
```
1. Brute Force Attacks:
   - Dictionary attacks on common passwords
   - Sequential username attempts
   - Automated password guessing tools

2. Social Engineering:
   - Calling support for password resets
   - Impersonating legitimate users
   - Exploiting weak identity verification

3. Credential Sharing:
   - Public posting of working credentials
   - Community credential pools
   - "Account trading" communities
```

#### Session Management Flaws

**Vulnerability Types**:
- **Session Hijacking**: Stealing active session tokens
- **Timeout Bypass**: Preventing automatic disconnection
- **Concurrent Sessions**: Multiple simultaneous logins
- **Session Persistence**: Maintaining connections after logout

**Technical Exploitation**:
```c
// Example session timeout bypass
while (connected) {
    send_keepalive_packet();
    sleep(30); // Send packet every 30 seconds
    // Prevents automatic timeout disconnection
}
```

### 2. Billing System Exploitation

#### Per-Minute Billing Bypass

**Methods**:
- **Connection Time Manipulation**: Altering connection duration logs
- **Call Detail Record (CDR) Modification**: Changing billing records
- **Free Number Exploitation**: Using toll-free or internal numbers
- **Time Zone Exploits**: Exploiting billing system time differences

**Technical Implementation**:
```
1. Free Number Access:
   - Identify internal provider numbers (0800, 0180)
   - Configure modem to dial these numbers
   - Route through provider's internal network
   - Access internet without billing

2. Billing System Injection:
   - Manipulate CDR generation
   - Insert false billing records
   - Exploit system timing vulnerabilities
   - Create zero-charge records
```

#### Flatrate Abuse

**Vulnerabilities**:
- **Unlimited Access**: Exploiting true flatrate offerings
- **Account Sharing**: Multiple users on single flatrate account
- **Trial Abuse**: Extended use of trial periods
- **Promotion Exploitation**: Abusing promotional offers

### 3. Network Infrastructure Exploitation

#### Modem Pool Vulnerabilities

**Attack Vectors**:
- **Direct Modem Access**: Bypassing authentication systems
- **Pool Hopping**: Switching between modem pools
- **Capacity Exploitation**: Overwhelming specific access points
- **Geographic Exploitation**: Using remote access numbers

**Technical Methods**:
```
1. Direct Modem Connection:
   ATDT <provider-modem-number>
   // Connect directly to modem pool
   // Bypass higher-level authentication
   // Access network at hardware level

2. Modem Pool Enumeration:
   - Scan provider number ranges
   - Identify modem pool numbers
   - Test direct connection attempts
   - Map available access points
```

#### Network Protocol Exploitation

**Vulnerability Types**:
- **Protocol Weaknesses**: Exploiting PPP, CHAP, PAP flaws
- **Routing Manipulation**: Altering network routing tables
- **DNS Exploitation**: Manipulating domain resolution
- **IP Address Spoofing**: Faking network identity

### 4. Social Engineering and Support System Exploitation

#### Customer Support Manipulation

**Techniques**:
- **Password Reset Requests**: Falsely claiming forgotten passwords
- **Account Creation**: Creating fraudulent accounts
- **Service Upgrades**: Manipulating support to upgrade services
- **Billing Disputes**: Disputing charges to obtain credits

#### Identity Fraud

**Methods**:
- **False Identity Creation**: Using fake personal information
- **Account Takeover**: Taking over legitimate user accounts
- **Identity Theft**: Using real person's credentials
- **Corporate Account Abuse**: Exploiting business account features

## Specific Provider Exploitation Techniques

### T-Online Exploitation Methods

#### 0190 Number Exploitation

**Background**:
- **0190 Numbers**: Premium-rate service numbers
- **Billing Complexity**: Complex inter-carrier billing arrangements
- **System Integration**: Multiple interconnected billing systems

**Exploitation Technique**:
```
1. Identify 0190 gateway numbers:
   - Scan 0190 number ranges
   - Identify internet gateway numbers
   - Test direct internet access

2. Billing System Manipulation:
   - Exploit inter-carrier billing delays
   - Use timing vulnerabilities
   - Create billing confusion

3. Internal Network Access:
   - Access provider's internal network
   - Route through internal systems
   - Exit to internet without billing
```

#### T-Online Classic Vulnerabilities

**System Characteristics**:
- **BTX Integration**: Legacy BTX system integration
- **Protocol Translation**: BTX to TCP/IP conversion
- **Authentication Bridge**: Multiple authentication systems

**Exploitation Methods**:
```
1. Protocol Translation Abuse:
   - Manipulate BTX-to-IP conversion
   - Exploit protocol bridge vulnerabilities
   - Bypass IP-level authentication

2. Authentication System Flaws:
   - Exploit BTX authentication weaknesses
   - Bridge BTX and IP authentication
   - Maintain session across systems
```

### Freenet Exploitation Techniques

#### Advertising Model Abuse

**Business Model**:
- **Free Service**: Advertising-supported internet access
- **Ad Display**: Required ad window during connection
- **Usage Tracking**: Monitoring user browsing habits

**Exploitation Methods**:
```
1. Ad Window Elimination:
   - Move ad window off-screen
   - Kill ad window processes
   - Block ad server connections
   - Modify host file to block ads

2. Connection Persistence:
   - Prevent automatic disconnection
   - Maintain connection without ads
   - Exploit timeout vulnerabilities
   - Bounce connection to reset timers
```

#### Authentication System Bypass

**Vulnerabilities**:
- **Simple Authentication**: Basic username/password systems
- **Account Creation**: Easy account creation process
- **Password Recovery**: Weak password reset mechanisms

### Arcor Exploitation Techniques

#### Network Independence Advantages

**System Features**:
- **Own Infrastructure**: Independent of Telekom network
- **Advanced Services**: Early adopter of new technologies
- **Business Services**: Complex business account features

**Exploitation Opportunities**:
```
1. Business Account Abuse:
   - Exploit business service features
   - Use business account features for personal use
   - Bypass consumer limitations

2. Technical Feature Abuse:
   - Exploit advanced authentication features
   - Use technical support features
   - Manipulate service configuration
```

## Technical Implementation Details

### Modem Configuration and Scripts

#### Initialization Strings

**Common Exploitation Strings**:
```
AT&F           // Factory reset
ATX3           // Blind dialing
ATS0=0         // Auto-answer disabled
AT&L1          // Enable speaker during dial
ATM0           // Speaker off after connect
AT&D2          // DTR normal operation
```

#### Connection Scripts

**Example Connection Script**:
```bash
#!/bin/bash
# German ISP connection script with exploitation features

PROVIDER_NUMBER="01901234567"
USERNAME="exploit@provider.de"
PASSWORD="password"

# Initialize modem
echo "ATZ" > /dev/modem
sleep 2

# Dial provider with blind dialing
echo "ATDT $PROVIDER_NUMBER" > /dev/modem
sleep 10

# Send authentication
echo "$USERNAME" > /dev/modem
sleep 2
echo "$PASSWORD" > /dev/modem
sleep 5

# Maintain connection (prevent timeout)
while true; do
    echo "AT" > /dev/modem  # Keepalive signal
    sleep 30
done
```

### Automated Exploitation Tools

#### Dialer Programs

**Features**:
- **Number Scanning**: Automatic provider number discovery
- **Credential Testing**: Automated username/password testing
- **Connection Maintenance**: Automatic timeout prevention
- **Logging**: Detailed connection and exploitation logs

#### Authentication Bypass Tools

**Capabilities**:
- **Brute Force Attacks**: Automated password guessing
- **Dictionary Attacks**: Common password testing
- **Session Hijacking**: Active session takeover
- **Protocol Exploitation**: PPP/CHAP vulnerability exploitation

## Community and Knowledge Sharing

### Online Communities

#### German Hacker Forums

**Platforms**:
- **BBS Systems**: Local bulletin board systems
- **Usenet Groups**: German-language hacking groups
- **IRC Channels**: Real-time chat and file sharing
- **Early Web Forums**: Provider-specific discussion groups

**Knowledge Sharing**:
- **Credential Exchange**: Working username/password sharing
- **Technical Documentation**: Exploitation method guides
- **Tool Distribution**: Custom exploitation software
- **Provider Updates**: New vulnerability discoveries

#### International Collaboration

**Cross-Border Cooperation**:
- **US-German Connections**: Hacker community exchanges
- **Technical Translation**: English-German documentation
- **Method Adaptation**: Adapting international techniques
- **Global Vulnerability Sharing**: International security research

### Publication and Documentation

#### Technical Publications

**German-Language Sources**:
- **Die Datenschleuder**: CCC hacker magazine
- **Local BBS Publications**: Regional technical guides
- **Usenet Postings**: Detailed technical discussions
- **Private Documentation**: Personal technique collections

**Method Documentation**:
```
Typical exploitation guide structure:
1. Provider Overview
   - Service details
   - Access numbers
   - Authentication method

2. Vulnerability Analysis
   - System weaknesses
   - Exploitation opportunities
   - Risk assessment

3. Technical Implementation
   - Required tools
   - Step-by-step instructions
   - Troubleshooting guide

4. Maintenance and Persistence
   - Connection maintenance
   - Detection avoidance
   - Long-term usage strategies
```

## Legal and Ethical Considerations

### Legal Framework (1990s Germany)

#### Computer Crime Laws

**Relevant Legislation**:
- **§ 202b StGB**: Computer sabotage (1997 amendment)
- **§ 263 StGB**: Fraud (applicable to service theft)
- **§ 303a StGB**: Data manipulation
- **§ 303b StGB**: Computer sabotage

**Legal Challenges**:
- **New Technology**: Laws not specifically designed for internet crimes
- **Jurisdiction Issues**: Cross-border internet access
- **Evidence Collection**: Technical challenges in proving crimes
- **International Cooperation**: Limited cross-border enforcement

#### Enforcement and Prosecution

**Law Enforcement Response**:
- **Limited Expertise**: Police had limited technical knowledge
- **Resource Constraints**: Few dedicated cyber crime units
- **Priority Issues**: Focus on more serious crimes
- **Technical Complexity**: Difficulty investigating technical cases

### Ethical Considerations

#### Hacker Ethics

**Justification Framework**:
- **Information Freedom**: Belief in free access to information
- **System Exploration**: Technical curiosity and learning
- **Anti-Commercialism**: Opposition to corporate control
- **Social Protest**: Resistance to telecommunications monopolies

**Community Standards**:
- **No Damage**: Avoid causing system damage
- **Learning Focus**: Emphasis on technical education
- **Knowledge Sharing**: Community benefit through sharing
- **Responsibility**: Consideration of consequences

#### Impact Assessment

**Economic Impact**:
- **Provider Losses**: Revenue loss from free access
- **Market Effects**: Impact on competitive dynamics
- **Innovation Pressure**: Forced security improvements
- **Consumer Benefits**: Eventually led to better pricing

**Technical Impact**:
- **Security Improvements**: Providers strengthened systems
- **Authentication Advances**: Better user verification
- **Network Monitoring**: Improved detection capabilities
- **Legal Framework**: Development of cyber crime laws

## Technical Evolution and Countermeasures

### Provider Security Improvements

#### Authentication System Enhancements

**Improvements Implemented**:
- **Stronger Passwords**: Complex password requirements
- **Multi-Factor Authentication**: Additional verification methods
- **Session Management**: Better timeout and session control
- **Account Monitoring**: Suspicious activity detection

#### Network Infrastructure Upgrades

**Security Enhancements**:
- **Encryption Implementation**: Secure connection protocols
- **Intrusion Detection**: Automated threat monitoring
- **Access Controls**: Granular permission systems
- **Audit Trails**: Comprehensive activity logging

### Detection and Prevention

#### Technical Detection Methods

**Monitoring Systems**:
- **Connection Analysis**: Unusual connection pattern detection
- **Authentication Monitoring**: Failed login attempt tracking
- **Usage Analysis**: Abnormal usage pattern identification
- **Network Scanning**: External vulnerability scanning

#### Legal and Administrative Measures

**Provider Responses**:
- **Account Termination**: Immediate suspension of abusive accounts
- **Legal Action**: Prosecution of systematic abusers
- **Technical Countermeasures**: System improvements to prevent abuse
- **Customer Education**: Information about security risks

## Legacy and Historical Significance

### Technical Legacy

#### Security Industry Impact

**Professional Development**:
- **Security Careers**: Many hackers became security professionals
- **Consulting Services**: Expertise commercialization
- **Product Development**: Security tools and services
- **Education Programs**: Formal cybersecurity education

#### Technical Innovation

**Advancements Driven**:
- **Authentication Systems**: Better user verification methods
- **Network Security**: Improved intrusion detection
- **Encryption Technologies**: Secure communication protocols
- **Monitoring Systems**: Comprehensive activity tracking

### Cultural Impact

#### Hacker Community Evolution

**Professionalization**:
- **Career Opportunities**: Transition to legitimate security work
- **Academic Integration**: University cybersecurity programs
- **Industry Recognition**: Security expertise validation
- **International Cooperation**: Global security community

#### Public Awareness

**Security Consciousness**:
- **Consumer Education**: Public awareness of security risks
- **Media Coverage**: Increased attention to cyber security
- **Policy Development**: Government focus on cyber security
- **Investment Growth**: Increased security spending

## Conclusion

The late 1990s period of German internet provider exploitation represented a unique convergence of:

**Technical Factors**:
- New and vulnerable internet infrastructure
- Inexperienced providers with limited security expertise
- Complex billing systems with exploitable weaknesses
- Rapid technological change outpacing security development

**Social Factors**:
- Hacker community curiosity and technical expertise
- High cost of internet access driving innovation
- Anti-establishment sentiment and information freedom ideals
- Community knowledge sharing and collaboration

**Economic Factors**:
- Transition from monopoly to competitive market
- Expensive internet access creating incentive for alternatives
- New business models with untested security
- Market pressure for rapid feature deployment

**Historical Significance**:
This period represents an important chapter in the history of:
- **Cybersecurity**: Early examples of network exploitation and defense
- **Internet Development**: Influence on network security practices
- **Hacker Culture**: Transition from exploration to professionalization
- **Legal Framework**: Development of computer crime legislation

The techniques and lessons from this era continue to influence modern cybersecurity practices, and the period serves as a valuable case study in the evolution of network security, the development of hacker culture, and the ongoing cat-and-mouse game between system attackers and defenders.

---

*Document compiled: March 2026*  
*Research scope: German internet provider exploitation, 1996-2000*  
*Sources: Historical documentation, technical analysis, and contemporary accounts*  
*Educational purposes only - modern internet exploitation is illegal and unethical*
