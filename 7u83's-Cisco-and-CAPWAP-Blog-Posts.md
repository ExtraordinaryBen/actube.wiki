## Cisco and CAPWAP I
By [7u83](https://web.archive.org/web/20141210190655/http://7u83.cauwersin.com/?author=2) | July 28, 2014

DSCF2332

A Cisco AIR-LAP1131AG-E-K9 with a serial cable connected, some switches and a cup of coffee.

So now I've got a Cisco Aironet 1131ag access point, and first it didn't wanted to join the [AC-Tube CAPWAP WLC](https://web.archive.org/web/20141210190655/https://github.com/7u83/actube) (which is still under development).

A long night of debugging and reading log files led me to the result that this access point isn't really [CAPWAP](https://web.archive.org/web/20141210190655/http://tools.ietf.org/html/rfc5415) conform, when using the latest [firmware 12.4.25e from May 2014](https://web.archive.org/web/20141210190655/http://software.cisco.com/download/release.html?mdfid=279537722&flowid=6775&softwareid=280775090&release=12.4.25e-JAO5&relind=AVAILABLE&rellifecycle=ED&reltype=latest) or maybe any other firmware available for this access point.

Things I've found out so far:

    The discovery request message sent by this AP does not contain any radio information message elements, although it's demanded by specification.
    The Num Encrypt field in the WTP descriptor message element is set to zero, followed by one byte of some data. This field must be between one (1) and 255, and it counts the number of the following encryption sub-elements where each is three bytes long. So if this field were allowed to be zero there shouldn't follow a single byte.
     A discovery response message which contains a mac address in the transport header and the M flag is set, confuses the message parser. The message by itself is correctly detected, but when reading the message elements, the parser thinks the whole message has a lot more bytes then it really has, because it reads the message length from the same position in the message as if there were no mac address present. So it gets some bytes from the mac address and treats them as message length.
    When parsing an ac descriptor message element it tells that the version sub-element 4 (hardware version) is unknown and stops parsing, discarding the whole discovery response message which brought the ac descriptor message element. If the software version (5) sub-element is placed before the hardware version element, then the parser doesn't stop and the discovery response is accepted.

I am very disappointed.

## Cisco and CAPWAP II
By 7u83 | August 13, 2014


After some hard days of debugging, coding and doc-reading, today my [Cisco 1131 LWAP](https://web.archive.org/web/20141210215712/http://7u83.cauwersin.com/?p=444) finally sent it's first  join request to my [Open Source CAPWAP WLC](https://web.archive.org/web/20141210215712/https://github.com/7u83/actube) (which is still in an early development stage).

I faced a number of problems:

It seems, nobody in the world has ever tried to join a Cisco LWAP to a third-party WLC, or if anybody did, she/he didn't share her/his experience, so Google wasn't helpful in that case.

Before you get a join request from the LWAP, you first have to establish a DTLS connection with the LWAP, but the LWAP won't accept your certificate, if it's not signed by Cisco. There seems to be no way to turn off certificate verification, also psk-authentication is not supported, so you have to install your own CA certificate on the LWAP, but you can't (permanently) install a certificate from within the CLI, only a WLC which the LWAP is joined to can do that, but the LWAP won't join a third-party WLC, because the third-party WLC hasn't a cisco-signed certificate ...
So you have two choices: buy a Cisco WLC or install a certificate from within the CLI that is not stored permanently, but sufficient to join a third-party WLC which then might push a certificate permanently to the LWAP. I have chosen the second way ;-).

But installing a temporary certificate from within the CLI didn't work as expected.
First of all, the LWAP does not install a certificate, if the start and end date of the certificate is outside the current LWAP's date. So I had to set the LWAP's time and date first. But, after successfully installing the certificate,  the problem was now, that the LWAP lost it's date setting, set it to January 1 1970, whenever it was going to join state. Maybe the LWAP expects in the discovery response message a manufacturer specific message element which sets the current time. Of course, my third-party WLC does not know about such a message element.
Next I've tried to use a certificate, which is valid from 1 Jan 1970 to the next decade, but that didn't work too. I have got some strange errors, which I have not analyzed further, because I figured out by accident, that installing the same certificate that is used by the WLC works fine, although the LWAP's time is set to zero when going join state.

The next problem was within the openssl library.

The WLC told the DTLS connection were successfully established, but the LWAP gave the following error messsage:

DTLS_CLIENT_ERROR: ../capwap/base_capwap/dtls/base_capwap_dtls_record.c:416 BD is not of DTLS Change Cipher Spec type

The reason was an expired timer in the openssl library. During the DTLS handshake process, after the server sent it's certificate, the LWAP needs too long to decode and verify the certificate an send it's answer. The timer in the openssl library, which is hard-coded initialized with a value of one second, expires, and the openssl library re-transmits it's certificate. But the LWAP expects in it's state the Change Cipher Spec Type message.

So the only way for now to establish a DTLS connection with the Cisco LWAP  is to use a patched openssl library, where the timeout duration is initialized with a bigger value than one second.

Maybe I will switch to gnutls in the future, in the hope there is the timeout duration configurable.

## Cisco and CAPWAP III
By [7u83](https://web.archive.org/web/20141210190700/http://7u83.cauwersin.com/?author=2) | August 14, 2014

As I wrote in my [last post](https://web.archive.org/web/20141210190700/http://7u83.cauwersin.com/?p=490) the Cisco LWAP resets it's clock to zero before joining the WLC, and my assumption was, that the WLC has to send the current time within the discovery response message encoded in a vendor specific payload.
Some digging throw the web and experimenting led me to the right message element, a vendor specific payload of type 151.

So now the Cisco LWAP  1131AG can establish a DTLS connection with [AC-Tube](https://web.archive.org/web/20141210190700/https://github.com/7u83/actube) while using your own root CA.

## Cisco and CAPWAP IV
By [7u83](https://web.archive.org/web/20141210215807/http://7u83.cauwersin.com/?author=2) | August 25, 2014

The never ending story ...

After my[ Cisco LAP](https://web.archive.org/web/20141210215807/http://7u83.cauwersin.com/?p=444) finally sent it's first join request to my [CAPWAP WLC](https://web.archive.org/web/20141210215807/https://github.com/7u83/actube), I stepped into the next problem. The LAP said, after receiving the join response from WLC, the WLC version were not supported. A deeper look at the logs showed, that the LAP was thinking, the WLC is running a software version of 0.0.0.0, which is probably classified as too old.
I still have no idea where the version information is taken from. The version information sub-elemet type 5 (software version) in the CAPWAP ac descriptor message element seems to be ignored by the Cisco LAP. A version information sub-element type 4 (hardware version) lets the LAP ignore the whole join response message or a discovery response message respectively.
After playing around with the version information sub-elements in the ac descriptor, I found out, that the LAP shows reactions if I include a version sub-element of type 1. In CAPWAP this sub-element is not defined, but the Cisco LAP seems to read the next 4 bytes following the vendor id of this sub-element and interprets them as version to be used for its own software. I'am not really sure, if I am right, but  I can say:

    If these bytes contain the same software version as the LAP is running (for example 7, 1,2,123) the LAP is happy and feels joined to the WLC, continues with change state event request.
    If these bytes represent a higher number than the LAP's software version (for example 50,1,2,123), the LAP wants to download an image file and sends an image data request message to the AC.

So, by giving the right software version number in the type 1 sub-element,  I've got the Cisco LAP actually joined and was finally able to send a configuration update request to change the WTP's name (as proof of concept).

But before my configuration update request was accepted, there was another hurdle to overcome. First the AP responded to my configuration update request with a non-sense response message. To be exact, the AP sent a CAPWAP header without a message, not even a control header or message header was included.

The cause for this behavior is a great example for the mindset of lazy programmers in conjunction with a specification like RFC 5415. There is no statement in the specification what sequence number the first request message has to have, sent either by the WLC or LAP. So I decided that [AC-Tube](https://web.archive.org/web/20141210215807/https://github.com/7u83/actube) starts with sequence number 0 (zero), when sending its first request message to the LAP. And that was the problem, because a sequence number of zero in the first message confuses the LAP.

The reason is probably a lazy implementation of the response cache in the LAP. In CAPWAP you have to remember the last response message you have sent, and if you receive a request message which sequence number corespondents to the sequence number of your last response message, you have probably received the request message again and must  re-transmit your last response message.
But that's not true for the very first request message you receive.

So I think, the programmer at Cisco has defined a last-response-buffer, which usually holds the last response sent, which is initialized with zero, and whenever a request message is received the LAP looks into the last-response-buffer, to see if there is a is a response message with the sequence number of the received message, to eventually re-transmit the response message.
So, if the very first request message, sent by the WLC,  has a sequence number of zero, it matches the the sequence number in the last-response buffer (because it is zero-initialized), and the LAP sends the content of the last-response-buffer (as re-transmission),  which generates a non-sense message, because there is actually no message in the last-response-buffer.

The special case of the very first request message seems not to be handled by the Cisco firmware.

## Cisco AP Certificate expired

By [7u83](https://blog.cauwersin.com/author/7u83) | September 3, 2022	

You might have some old Cisco APs like an Aironet 1142 or 1132, and you can't them join to a Cisco WLC, because the manufacturer installed certificates (MIC's) on the APs are expired.

So you have two options.
If your controller's software version is high enough, it will understand the following command, which will allow the APs to join:

    config ap cert-expiry-ignore mic enable

if not, change the time on your controller like this:

    config time ntp delete 1
    config time manual 03/03/18 12:12:12

## DTLS_set_timer_cb in OpenSSL 1.1.1

By [7u83](https://blog.cauwersin.com/author/7u83) | August 29, 2022	

A few years ago I had problems connecting a [Cisco 1131 LWAP](https://blog.cauwersin.com/2014-08-13-capwap-and-cisco-ii) to an Open Source CAPWAP WLC and figured out a hard coded DTLS timeout of one second in the Open SSL library as the reason. So at that time I asked in the OpenSSL developer forum, if this could be made configurable, but got answered, I should fix the client.
Of course, fixing the client was no option, so I ended up [patching the SSL library](https://git.planix.org/planix.org/actube/src/branch/master/src/contrib/openssl-1.0.2_cisco.patch) and link the WLC against the patched version.
But now, finally, some years later, there is in OpenSSL 1.1.1. the possibility to[ configure the DTLS timeout](https://www.openssl.org/docs/man1.1.1/man3/DTLS_timer_cb.html).
But, the documentation is poor as usual for OpenSSL. What has the DTLS_timer_cb function to return? The timeout in seconds, in milliseconds, nanoseconds? Is it just the timeout value to return or do I have to return some absolute time in the future from now? And what is the timer_us parameter for? After digging into the OpenSSL source code, I now know, the timer_us parameter is always zero, and the function has to return the timeout in microseconds.
Maybe this helps someone, who does not know what to return from DTLS_timer_cb, too.