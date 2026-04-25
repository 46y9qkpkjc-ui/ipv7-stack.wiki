# IPv7 IETF Standardization Process

## Current Status

**Status**: Standards Track Internet-Draft Published
**Draft**: [draft-subbiah-ipv7-00](https://datatracker.ietf.org/doc/draft-subbiah-ipv7/)
**Submitted**: April 25, 2026
**Expires**: October 27, 2026 (6-month validity)
**Next Version**: draft-subbiah-ipv7-01 (planned August 2026)

## Timeline to RFC

```
April 2026:      draft-subbiah-ipv7-00 published
                 |
                 v
May 2026:        Community feedback gathering
                 IETF leadership outreach begins
                 |
                 v
June 2026:       Feedback synthesis & planning
                 |
                 v
August 2026:     draft-subbiah-ipv7-01 prepared
                 Community feedback incorporated
                 |
                 v
September 2026:  Submit draft-01
                 Seek working group adoption
                 |
                 v
November 2026:   IETF 119 Meeting
                 Potential WG discussions
                 |
                 v
2027:            WG processing & refinements
                 Multiple draft versions
                 |
                 v
2028+:           RFC publication
```

## Working Group Path

IPv7 is being considered for adoption by IETF working groups in these areas:

### Internet Area (INT)
- **Why**: IPv7 is a core IP protocol
- **Status**: Outreach in progress
- **Contact**: Area Director (Internet)
- **Relevance**: Full IP-layer protocol specification

### Routing Area (RTG)
- **Why**: IPv7 requires routing protocol support (BGP, OSPF)
- **Status**: Outreach planned
- **Relevance**: Routing implications and interoperability

### Security Area (SEC)
- **Why**: Cryptography (Ed25519) and security mechanisms
- **Status**: Security review coordination
- **Relevance**: Ed25519 usage, threat model analysis

## How to Get Involved

### 1. Review the Draft

Read the full IETF draft:
https://datatracker.ietf.org/doc/draft-subbiah-ipv7/

**Key sections**:
- **Sections 1-3**: Introduction and motivation
- **Section 4**: Protocol overview
- **Sections 5-8**: Detailed packet format and processing
- **Section 18**: Security considerations (critical for review)
- **Section 19**: IANA considerations

### 2. Provide Feedback

#### On GitHub
Comment on [GitHub Issues](https://github.com/46y9qkpkjc-ui/ipv7-stack/issues):
- Label your comment with `[draft-feedback]`
- Reference specific section numbers
- Provide constructive suggestions

#### On IETF Mailing Lists
Once you've subscribed, email feedback to:
- `ietf@ietf.org` (main IETF list)
- `int-discuss@ietf.org` (Internet Area)
- Subject: `[IPv7] comment on draft-subbiah-ipv7-00`

### 3. Attend IETF Meetings

**IETF 119** (November 2026):
- Location: [TBD](https://www.ietf.org/meeting/)
- IPv7 side meeting or lightning talk planned
- Networking opportunity with protocol designers

### 4. Contribute Code

Build on IPv7:
- Rust implementation improvements
- Implementations in other languages
- Integration examples
- Performance benchmarks

See [[Community & Contributing]] for guidelines.

## IETF Mailing Lists

### Subscribe

Go to: https://www.ietf.org/mailman/listinfo/

**Key lists**:
- **ietf@ietf.org**: Main IETF discussions
- **general@ietf.org**: General IETF topics
- **int-discuss@ietf.org**: Internet Area discussions
- **rfc-interest@ietf.org**: RFC tracking

### Etiquette

- **Lurk first**: Read for 1-2 weeks before posting
- **Be respectful**: Polite, constructive tone
- **Stay on topic**: Keep discussion relevant to IPv7
- **Search archives**: Check if your question was already answered
- **Use threading**: Reply to specific messages

## RFC Process Overview

### Stage 1: Internet-Draft (Current)
✅ **Completed**: Draft published and is valid

### Stage 2: Working Group Discussion (2026-2027)
- Working group adoption (WG) or AD sponsorship
- Multiple review rounds
- Revision iterations (draft-01, draft-02, etc.)
- Consensus building

### Stage 3: IESG Review (2027)
- IESG (Internet Engineering Steering Group) review
- Area Director evaluation
- GenART review (general IETF review team)
- Possible IETF-wide last call

### Stage 4: RFC Publication (2028+)
- RFC number assignment
- Publication in RFC Editor queue
- Final RFC published
- IPv7 becomes official IETF standard

## Types of RFCs

IPv7 is targeting:
- **Standards Track** (current path)
  - Formal internet standard
  - Full IETF process
  - Long-term support

Alternatives (not planned):
- **Informational**: Describes technology without standardization
- **Experimental**: Advanced, may not deploy widely
- **Best Current Practice**: Operational guidance

## Success Metrics

### Short-term (2026)
- ✅ Draft published
- 🎯 Working group interest expressed
- 🎯 15+ IETF community members engaged
- 🎯 Implementation feedback from external groups

### Medium-term (2027)
- 🎯 WG adoption secured
- 🎯 draft-01 and draft-02 published
- 🎯 Security review completed
- 🎯 IESG review passed

### Long-term (2028+)
- 🎯 RFC published (e.g., RFC XXXX)
- 🎯 Multiple independent implementations
- 🎯 Real-world deployment pilots

## Challenges & Mitigation

### Challenge: IPv7 is a significant protocol change
**Mitigation**: 
- Comprehensive specification
- Reference implementation proof
- Clear transition guidance
- Backward compatibility discussion

### Challenge: Cryptography review
**Mitigation**:
- Using IETF-approved Ed25519
- Dedicated security section in draft
- Explicit threat model
- Early SEC area engagement

### Challenge: Deployment complexity
**Mitigation**:
- Phased deployment guidance
- Interoperability examples
- Performance benchmarks
- Real-world use cases

## Resources

### Official IETF Resources
- [IETF Datatracker](https://datatracker.ietf.org/) - Draft tracking
- [IETF RFC Index](https://www.ietf.org/rfc.html) - RFC archive
- [IETF Mailing Lists](https://www.ietf.org/mailman/listinfo/) - Subscribe
- [IETF Meetings](https://www.ietf.org/meeting/) - Upcoming meetings

### IPv7 Resources
- [IETF Draft](https://datatracker.ietf.org/doc/draft-subbiah-ipv7/)
- [GitHub Repository](https://github.com/46y9qkpkjc-ui/ipv7-stack)
- [[Getting Started]] - Quick start guide
- [[Protocol Overview]] - Design details

## Questions?

- **About IETF Process**: Ask on IETF mailing lists
- **About IPv7**: [GitHub Issues](https://github.com/46y9qkpkjc-ui/ipv7-stack/issues)
- **Direct Contact**: ak.nadar@apexadversary.com

---

**Last Updated**: April 28, 2026
**Next Update**: After draft-01 submission (August 2026)