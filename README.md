*This project has been created as part of the 42 curriculum by ***haboucha****

---

## Description:

NetPractice is an educational project from the 42 curriculum designed to strengthen the understanding of computer networking fundamentals.
The main goal of this project is to learn how to correctly configure IP networks in order to enable communication between different machines, whether they are located on the same local network or on separate networks.

Through a series of practical exercises, N etPractice introduces and reinforces essential networking concepts such as:

- IP addressing

- subnet masks (CIDR)

- routing

- gateways

- LAN-to-LAN and LAN-to-Internet communication.

---

## Instructions:

This project does not require any compilation, installation, or execution of code.
NetPractice is a browser-based networking exercise platform where all configurations are performed directly within the provided interface.

To complete the project:

#### 1. Open the project page, download the ZIP file (net_practice.1.9.tgz) in your session, and extract the files into any folder of your choice.

#### 2. In this folder, run the run.sh file. This shell script will launch a web server and open your preferred web browser to the dedicated page.

 #### 3. The interface should open in your browser. You will see a welcome message and two choices :
    - Training   : used for practice with personal configurations. There are 10 levels available for training. 
    - Evaluation : used to assess your understanding of networking and this tool,  
                    Configure IP addresses, subnet masks, gateways, and routes as required.

#### 4. If you choose either option, you are required to enter your login.

#### 5. The first thing you should do is complete all training levels. Once you validate each level and the network communication works correctly, click Check Again to retrieve your configuration, then submit it in the root of your repository before pushing your project.

-----

## Resources:

[OSI Model](https://www.cloudflare.com/fr-fr/learning/ddos/glossary/open-systems-interconnection-model-osi/)

7 - Application Layer(https(Web browser),FTP(Downoald),SMTP(mail));

6 - Presntation Layer (tarnsfer Data (Application) to machine language(Data-> Translition-> Data compression));
Encryption

5 -Session Layer: 
    -Transmission Mode(Simplex mode/Half-duplex mode/Full-duplex mode);
    -Authentication
    -Authorization
    -Session Management

7-6-5(Software Layrs)


4 -Transport Layer 
    1-data transfer (Data -> segmentation(order /sequence number) -> desgmentation);
    2- Flow control (Transfer rate);
    3- Determine Protocol :
        - TCP(Transmission control Protocol) = connection - orientd transmission
        - UDP(User Datagram Protocol) = connection-less transmission 


3- Network Layer
    1-Logical Addressing
        (IP recepteur + IP emitteur + Data Segment) = Packet(data unit)

    2- Routing (choice best route ( Protocols RIP - OSPF));


2- Data Link Layer:(framing - Access for media for upper layers)
    MAC Address -> Media Access Control 
    ( MACR+MACS+ IP recepteur + IP emitteur + Data Segment + Trail) = Frame (data unit) == Frame Encpasulation
    != Frame Decpsulation 

    1-uppers Layer --> Acces The media --> tarnsmisison media(cable ,sans fil)
    2- ERROR Detection &Correction 
        - Parity Checking (stream of bits  parity is odd the parity = 1 else parity is even  =  0)
        - Check Sum (parity)
        - CRC (Cyclic redundancy check)
        - CSMA (carrier Sense Multiple Access) evite collision


1 - Physical Layer

    Bits -> Signals -> media 


[TCP/IP](https://www.frameip.com/tcpip/)
5-Application(HTTPS,TLS,DNS)
4-Transport(TCP,UDP)
3-Internet(IP(V4,V6))
2-data Link(Ethernet,Wirless LAN)
1-Physical

[subneting](https://www.youtube.com/watch?v=LCTZ1kJvC70)

[Default Gateway](https://www.youtube.com/watch?v=pCcJFdYNamc)

[Router/switch](https://www.youtube.com/watch?v=_ifRgCb8o60&t=30s)

