Welcome to the Factorio Learning Environment Roadmap.

## June

### Week of June 29th
- implement proper logging
- Get mine-dojo like seamless pip integration
- publish fle to pypi.prg

#### restructure code base around new gym environment
* validate installation publish, build, etc.

* python package 

* data inside of fle

* leaderboard/docs

* max_assistant_length

* Legacy Task-Based Configuration

* Adopt Neel's structure with one tweak - move examples/ to top level ask harshit.

* Top level examples that are decoupled from fle - add examples/{agents/eval} for implementation examples not part of module install.

* Remove unused code: given the restructuring its clear that a lot of code has been broken and needs to either be fixed or be removed. For example /data and many submodules in /eval either need a workflow which will help me confirm they work as intended or we need to come to a decision and remove them.

* Fix the rocket test: Either make it deterministic or remove.

* fle/env/tools/agent/connect_entities/server.lua uncommented

* legacy everything

* It is recommended to keep the integrated GitHub Actions at their latest versions, updating them frequently.

## July

- Do training runs for our own FLE models
- release CLI tool for effortless leaderboard testing
- support multi-agent integration with an oxford researcher
- determine whether or not 2.x integration will happen

#### hackathon from the 11-12th

- finetuning speedrun

## presentations
- ~~cohere (kian)~~
- gpu mode (tbd)


* The author should explain how 'mod p' plays a role in the elliptic curve equation as well as the equations for the slopes. The modular arithmetic is clearly important for the purposes of cryptography, but it would be unclear to a typical reader why one can modify the garden variety elliptic curve equation using mod p (in fact, it is even unclear what it means visually for a curve to be defined mod p). 
* ⁠⁠Section 3.2 seems to conflate the abstract notion of elliptic curve point addition with the cryptographic application. It is better to discuss point multiplication abstractly (some visual aids for the process would also be helpful) and then readdress the binary digits application and the Double-And-Add algorithm in section 4.
* In section 4, finite fields have not been defined, and the connection between F_p and the mod p seen in the elliptic curve equation is not made. This essentially ties in with the earlier comment about the appearance of mod p in the elliptic curve equation as the fact that section 3 was done over a finite field instead of over the reals should have been explained much earlier. The recommendation here (which ties in with many of the earlier comments) would be to move the description of the ECDLP to the introduction so that the reader is able to appreciate that ECC is built on the intersection of group theory and modular arithmetic from the getgo. Then, in section 2, the author should define a finite field and, of course, highlight the crucial example of Z_p. This would allow the author to begin section by justifying that the relevant equation for elliptic curves is the one defined over F_p, thus causing the mod p to emerge. 
* ⁠⁠In section 4, it is best to make explicit the translation between the elliptic curve problem and the cryptographic problem, such as by identifying what parts of the elliptic curve representation correspond specifically to the encrypted message, the key etc. 
* ⁠⁠Section 5 should be expanded upon to better describe how the applications make use of the properties of ECC mentioned throughout the paper, rather than simply describing these as examples.
* ⁠⁠Once again, in section 6, the content of the paper should be alluded to, rather than simply appealing to the fact that ECC is a widely used cryptographic method.
* The choice of citations can be improved. Firstly, the author should not be citing Wikipedia articles. Furthermore, almost all the citations used are online resources, where in at least some instances throughout the paper, the information cited can be found in most formal introductory texts about ECC.