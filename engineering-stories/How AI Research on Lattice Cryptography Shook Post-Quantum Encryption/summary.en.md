# Engineering Stories: How AI Research on Lattice Cryptography Shook Post-Quantum Encryption

* **Authors**: Cryptography Incident Review Group (CIRG), Anthropic, Cloudflare, NSA, and the UK NCSC
* **Publication Date**: November 30 to December 2, 2026 (information as of December 3, 2026)
* **Source Link**: [https://cirg.org/statements/1/](https://cirg.org/statements/1/)
* **More Sources**: [Anthropic's announcement on X](https://x.com/AnthropicAI/status/2127538548119339339), [Cloudflare: Post-quantum cryptography is still safe](https://blog.cloudflare.com/pq-is-still-safe/), [NSA press release](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/), [joint statement of eight companies](https://www.anthropic.com/news/joint-statement-post-quantum-cryptography), and [UK NCSC statement](https://www.ncsc.gov.uk/news/ncsc-advises-urgent-action-on-migration-to-post-quantum-cryptography)

This document summarizes a handful of public statements from the last days of November and the first days of December 2026. It is a personal summary, not official material, and not endorsed by the authors. All rights remain with the respective authors. I highly recommend reading the originals, because this story is still moving and details may change.

*For a few days it looked like AI had broken the internet's locks. The primary sources tell a calmer and more useful story. (This opening line is my own framing, not from the sources.)*

## Before You Get Started
* I summarize key points from useful engineering posts to learn and review quickly.
* Simply click on `Ask AI` links after each section to dive deeper.

## 1. What Anthropic Published

**Summary**: On November 30, Anthropic released four theoretical papers on lattice cryptography. Lattices are the math behind two post-quantum standards from NIST, ML-KEM for key exchange and ML-DSA for signatures. The main paper describes a quantum algorithm that, on paper, attacks some of the problems these standards rely on faster than any known method. The catch is that it only wins for very large key sizes, much larger than anyone uses. At real key sizes it is still dramatically slower than existing attacks, and Anthropic says it tried to turn it into a practical threat and could not. The results came from unreleased Claude models, and Anthropic shared drafts with outside cryptographers and the US government before publishing.

**Example**: Anthropic still calls ML-KEM and ML-DSA two of the strongest public-key algorithms available. What changed is its long-term confidence in structured lattices, which it describes as a limited signal that weaknesses might be found later. Its other three papers go the opposite way: they raise confidence in unstructured lattices, which are slower but give an attacker less to work with. Anthropic's advice is to keep moving to post-quantum cryptography, use hybrid setups, and build systems that can swap an algorithm quickly.

**Link for More Details**:
[Ask AI: What Anthropic found and what it did not](https://alisol.ir/?ai=Anthropic%20lattice%20cryptography%20papers%20ML-KEM%20ML-DSA%20structured%20lattices%7CCIRG%2C%20Anthropic%2C%20Cloudflare%2C%20NSA%20and%20UK%20NCSC%7CHow%20AI%20Research%20on%20Lattice%20Cryptography%20Shook%20Post-Quantum%20Encryption)

## 2. What the Independent Cryptographers Said

**Summary**: The Cryptography Incident Review Group published its first assessment the same day. Anthropic had shared the results with several of its members on November 16. The group calls the attack "galactic": it needs far more computation than the best earlier attacks, which are already far out of reach, and it needs a large quantum computer on top of that. To give a sense of scale, it says even 2^1000 quantum operations would fall well short of attacking the smallest parameter sets, ML-KEM-512 and ML-DSA-44.

**Example**: The result matters in a narrower way. It says that if these standards were scaled up in a certain way, their quantum security would grow much more slowly than people believed. ML-KEM and ML-DSA reach higher security levels by adding more small building blocks while keeping each block at a fixed size of 256, so the asymptotic gain does not apply directly to how they are built. The group still expects the attack to be improved soon, and the open question is whether those improvements will lower the real cost of breaking the standards. Its advice: keep migrating, pick the highest security level your application can support, combine schemes with different mathematical foundations, design for agility, and ask NIST to standardize more designs based on different ideas.

**Link for More Details**:
[Ask AI: Why the attack is called galactic](https://alisol.ir/?ai=Why%20a%20galactic%20quantum%20algorithm%20does%20not%20break%20ML-KEM%20today%7CCIRG%2C%20Anthropic%2C%20Cloudflare%2C%20NSA%20and%20UK%20NCSC%7CHow%20AI%20Research%20on%20Lattice%20Cryptography%20Shook%20Post-Quantum%20Encryption)

## 3. Why Cloudflare Says Your Data Is Still Safe

**Summary**: Cloudflare's post says the research is purely theoretical and does not affect deployed cryptosystems. It gives two reasons. First, the hardware does not exist: a straightforward implementation would need at least billions of logical qubits, while today's quantum computers have on the order of thousands of qubits. Second, the runtime is hard to imagine: on the parameters used in practice, it says the attack would need more resources than are available in our galaxy.

**Example**: Cloudflare adds that quantum computers are far more likely to break elliptic curves and RSA before they break lattices. That is the reason the advice is to speed up the move, not slow it down. It also reports that 73 percent of human traffic to its network is already protected by post-quantum encryption. The post describes AI as something that speeds up how fast we learn the real security level of a system, in both directions, and says that if a cryptosystem is fundamentally secure, neither AI nor a quantum computer will break it.

**Link for More Details**:
[Ask AI: Why RSA and elliptic curves fall first](https://alisol.ir/?ai=Post-quantum%20cryptography%20Cloudflare%2073%20percent%20traffic%20RSA%20elliptic%20curve%20before%20lattices%7CCIRG%2C%20Anthropic%2C%20Cloudflare%2C%20NSA%20and%20UK%20NCSC%7CHow%20AI%20Research%20on%20Lattice%20Cryptography%20Shook%20Post-Quantum%20Encryption)

## 4. What the Governments Said on December 2

**Summary**: The White House cyber office, the NSA and CISA issued a joint statement. It says American AI companies have disclosed discoveries that affect the security of some cryptography in use today, and that the current assessment is that these advances do not present an immediate and widespread threat. The statement does not name the companies or the algorithms. The same day the NSA told operators of national security systems to speed up their move to post-quantum cryptography, and it described the combination of these discoveries and quantum computing as a significant threat. It pointed out that adversaries are already collecting encrypted data to decrypt later.

**Example**: The NSA put special weight on firmware signatures and hardware roots of trust, because they are hard to update during a device's lifetime, and said to demand quantum-resistant protection when buying equipment. Its list of actions: inventory your cryptographic dependencies, assess the risk, then triage and implement, and make sure systems have enough processing power and memory for future algorithm updates. The UK NCSC repeated its own timeline, asking organizations with high-value data or critical systems to finish the highest-priority work by January 1, 2031, and said most users should keep a measured approach. Eight companies, Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI and Oracle, put out a one-sentence statement backing the US guidance and asking for faster migration.

**Link for More Details**:
[Ask AI: What the agencies did and did not say](https://alisol.ir/?ai=NSA%20CISA%20ONCD%20joint%20statement%20December%202%202026%20post-quantum%20migration%7CCIRG%2C%20Anthropic%2C%20Cloudflare%2C%20NSA%20and%20UK%20NCSC%7CHow%20AI%20Research%20on%20Lattice%20Cryptography%20Shook%20Post-Quantum%20Encryption)

## 5. What You Can Do Now

**Summary**: Nothing in these sources says today's internet traffic or bank accounts are suddenly unsafe, and none says RSA has been broken. The practical advice is the same across the statements. For most people, keep devices, browsers and apps updated, since updates turn on post-quantum key exchange for you. For engineers, find where your code and services use RSA, elliptic curves and Diffie-Hellman, put cryptography behind an interface you can swap, and turn on hybrid key exchange where it exists. For organizations, do not pause the migration, protect long-lived secrets first, and ask your vendors and cloud providers for their post-quantum plans.

**Example**: My own reading, not from the sources: the useful habit here is crypto-agility. If swapping an algorithm takes a week of changes across a hundred services, you are slow; if it is one config change and a rollout, you are ready for whatever the next paper says. Also notice what the sources agree on: a wave of rumors can say far more than the evidence does, and the right reaction is to read the primary statement. This section is my own framing.

**Link for More Details**:
[Ask AI: A practical post-quantum checklist](https://alisol.ir/?ai=Crypto-agility%20inventory%20hybrid%20key%20exchange%20post-quantum%20migration%20checklist%7CCIRG%2C%20Anthropic%2C%20Cloudflare%2C%20NSA%20and%20UK%20NCSC%7CHow%20AI%20Research%20on%20Lattice%20Cryptography%20Shook%20Post-Quantum%20Encryption)

---
**About the summarizer**

I'm *Ali Sol*, a Backend Developer. Learn more:
* Website: [alisol.ir](https://alisol.ir)
* LinkedIn: [linkedin.com/in/alisolphp](https://www.linkedin.com/in/alisolphp)
