# Technē

**A deterministic craft layer for MCP servers, grounded in LLM-authored X3D.**

Technē sits between a language model and an MCP tool server. It checks every tool call against the conventions a format's schema does not encode, repairs what can be repaired, blocks what cannot and says how to fix it, and will not call a scene done until it has been rendered and looked at.

- **Paper:** *Technē: A Deterministic Craft Layer for Model Context Protocol Servers, Grounded in LLM-Authored X3D.* Web3D 2026 (Doha), full paper. [doi:10.1145/3822516.3834883](https://doi.org/10.1145/3822516.3834883)
- **2nd Prize, Web3D 2026 AI Tool Competition** ([official winners page](https://web3d.siggraph.org/2026/competitions-winners/))
- **2nd place, Web3D 2026 HAnim Competition**, for the DJ Skeleton rig built with it

![LOA5 Anatomy Explorer: the left clavicle selected, with its description and articulations](img/anatomy_explorer_clavicle.jpg)

## The problem

A model driving an X3D tool server can produce a scene that passes every validator and is still dead on screen:

- a `containerField` is dropped, so a texture or a humanoid skeleton silently vanishes;
- a ROUTE points at a field that does not exist, so an animation never fires;
- interpolator `key` and `keyValue` lengths disagree, so motion corrupts;
- the document is schema-valid and renders blank.

None of these raise an error. The schema says what is *allowed*; it does not say which slot a node belongs in or what order to build things in. That know-how is craft, and Technē is where it lives.

## How it works

```
  model  ── tool call ──►  TECHNĒ  ── repaired call ──►  MCP server
         ◄── result, or             1  argument repair
             a named fix            2  craft rules: repair, or block and say why
                                    3  render-and-look gate
```

- **Deterministic.** No model runs inside Technē. The same call gets the same answer every time.
- **The error message is the fix.** A blocked call comes back with the correction to apply, not just a rejection.
- **Silent on correct input.** If the call was already right, Technē passes it through unchanged.
- **Rendered before done.** A scene that has not been rendered and found non-blank is not finished.

The paper has the full design and its limits.

## Measured

A fixed set of authoring tasks was run through the Web3D Consortium `x3d_mcp` server with and without Technē in front of it. The tasks carry five documented authoring mistakes plus one clean control.

| | without Technē | with Technē |
|---|---|---|
| Mistakes that reach the scene silently | 2 of 5 | 0 of 5 |
| Mistakes rejected with no fix offered | 3 of 5 | 0 of 5 |
| Mistakes caught with a named fix | 0 of 5 | 5 of 5 |
| False positives on the clean control | 0 | 0 |

The cost was nine extra tool round-trips across the set to reach correct scenes.

This is a small, hand-checkable task set, not a benchmark suite. The render gate checks that a scene is alive, not that it is right: a non-blank scene can still be mis-scaled or the wrong colour.

## Built with it

**[LOA5 Anatomy Explorer](https://euphememe.github.io/x3d_mcp/anatomy_explorer.html)** (live). All 256 parts of the HAnim LOA-5 human skeleton, each one clickable, with its description, articulations, guided lessons and a quiz. Built on the Web3D Consortium's open HAnim bone archive by Don Brutzman, Joe Williams, John Carlson and Damon Hernandez.

**DJ Skeleton.** The same 256-part skeleton performs a DJ set on four turntables and a four-channel mixer: it changes records by hand, rides the faders through beat-matched handovers, and dances on the tempo grid the music is cued to. 2nd place, Web3D 2026 HAnim Competition.

![DJ Skeleton on stage between two speaker stacks](img/dj_skeleton_stage.jpg)

More live scenes: [classroom skeleton](https://euphememe.github.io/x3d_mcp/classroom_skeleton.html) and the [Shasta caves archive](https://euphememe.github.io/shasta-caves/).

## Upstream contributions

Work that came out of Technē and went back to the Web3D Consortium's [`x3d_mcp`](https://github.com/Web3DConsortium/x3d_mcp):

| Pull request | Status |
|---|---|
| [#9](https://github.com/Web3DConsortium/x3d_mcp/pull/9) Fix X3DOM renderer crashes and ROUTE semantic-checker false positives | merged |
| [#10](https://github.com/Web3DConsortium/x3d_mcp/pull/10) X_ITE render backend, semantic validators and autofix | merged |
| [#11](https://github.com/Web3DConsortium/x3d_mcp/pull/11) Read Script and ProtoInstance fields in ROUTE validation | merged |
| [#25](https://github.com/Web3DConsortium/x3d_mcp/pull/25) coordIndex health checks for IndexedFaceSet | open |

## Code

The version submitted to Web3D 2026 is public on the [`techne` branch](https://github.com/EUPHEMEME/x3d_mcp/tree/techne/techne) of the `x3d_mcp` fork. Current development is not public; it is available to collaborators on request.

## Cite

```
Alexander H. Hoffman. 2026. Technē: A Deterministic Craft Layer for Model Context
Protocol Servers, Grounded in LLM-Authored X3D. In Web3D '26: The 31st International
ACM Conference on 3D Web Technology. https://doi.org/10.1145/3822516.3834883
```

## Contact

Alexander H. Hoffman, EUPHEME Technologies LLC. alex@euphe.me

Generative AI (Claude) was used as a tool under the author's direction.
