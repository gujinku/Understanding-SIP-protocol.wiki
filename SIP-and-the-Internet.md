Welcome to the Understanding-SIP-protocol wiki! This wiki is the learning notes from the book.<<SIP: Understanding the Session Intitiation Protocol>>

# SIP and the Internet
The Session Initiation Protocol (SIP) is a new signaling, presence and instant messaging protocol developed to set up, modify, and tear down multimedia sessions, request and deliver presence and instant message over the internet.

## Signaling Protocol
As the name implies, the protocol allows two end points to establish media sessions with each other. The main signaling functions of the protocol are as follows:
* Location of an end point;
* Contacting an end point to determine willingness to establish a session;
* Exchange of media information to allow session to be established;
* Modification of existing media sessions;
* Tear-down of existing media sessions.

SIP has also been extended to request and deliver presence information (on-line / off-line status and location information such as that contained in a "buddy" list) as well as instant message sessions. These functions include:
* Publishing and uploading of presence information;
* Requesting delivery of presence information;
* Presence and other event notification;
* Transporting of instant messages.

## The Internet Engineering Task Force
SIP was developed by the **IETF**. To quote "The Tao of the IETF": "The internet Engineering TAsk Force is a loosely self-organized group of people who make technical and other contributions to the engineering and evolution of the Internet and its technologies."

Internet-Drafts (I-Ds) are the working documents of the group; anyone can author one on any topic and submit it to the IETF. There is no formal membership in the IETF; anyone can participate. Every I-D contains the following paragraph on the first page: "Internet-Drafts are documents valid for a maximum of six months and may be updated, replaced, or obsoleted by other documents at any time. It's is inappropriate to use internet-Drafts as reference materials or to cite them other than as work in progress."

Internet standards are archived by the IETF as the Request for Comments series of numbered documents. As changes are made in a protocol, or new versions come out, a new RFC document with a new number is issued, which "obsoletes" the old RFC. Anyone with internet access can download any I-D or RFC at no charge using the World Wide Web, ftp, or e-mail.

The IETF is organized into working groups, which are chartered to work in a particular area and develop a protocol to solve that particular area. Each working group has its own archive and mailing list, which is where most of the work gets down. The IETF also meets three times per year.

## A brief history of SIP
SIP was originally developed by the IETF Multi-Party Multimedia Session Control Working Group, known as MMUSIC. The protocol was published as RFC 2543[3] in April 1999. In September 1999, the SIP working group was established by the IETF to meet the growing interest in the protocol.

SIP incorporates elements of two widely used Internet protocols: Hyper Text Transport Protocol (HTTP) used for Web browsing and Simple Mail Transport Protocol (SMTP) used for e-mail. From HTTP, SIP borrowed a client-server design and the use of URLs and URIs.  From SMTP, SIP borrowed a text-encoding scheme and header style. E.g. SIP reuses SMTP headers such as To, From, Date and subject.

Regarding to the TLS, please refer to this blog:
http://www.moserware.com/2009/06/first-few-milliseconds-of-https.html