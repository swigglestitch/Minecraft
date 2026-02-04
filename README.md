# minecraft windows 7 edition

this repository is a non-profit, community-driven recreation of minecraft, written entirely in c#, designed as a hybrid between bedrock and java editions.

the core objective is to faithfully replicate minecraft java edition 1.21.11 while using a bedrock-style architecture, with the added goal of running on windows 7 and newer systems. this project prioritizes parity, consistency, and long term compatibility over platform lock-in.

this project is purely technical and educational. it is not affiliated with, endorsed by, or connected to mojang or microsoft in any way.

## vision

minecraft has fragmented over time into multiple editions with differing mechanics, update schedules, and behaviors. this project explores an alternative approach where one codebase delivers consistent behavior across platforms without sacrificing accuracy.

minecraft windows 7 edition aims to combine the strengths of both worlds:
- the deterministic, parity-focused behavior of java edition
- the structured, platform-friendly runtime style of bedrock edition

the result is a unified experience that behaves like java, runs like bedrock, and remains accessible to older systems.

## goals

- 1:1 gameplay parity with minecraft java edition 1.21.11  
- hybrid bedrock + java architecture with strict behavioral accuracy  
- support for windows 7 and newer operating systems  
- accurate redstone, entity ai, world generation, and combat mechanics  
- deterministic and consistent behavior across all supported systems  
- clean, maintainable c# code focused on correctness first  
- long term version consistency without feature drift  

## non-goals

- monetization of any kind  
- original gameplay changes or balance modifications  
- redistribution of proprietary assets  
- replacing or competing with official minecraft releases  

this is not a reimagining or reinterpretation. accuracy and parity come first.

## legal note

this project does not ship with copyrighted minecraft assets. all textures, sounds, and other proprietary content must be supplied by the user from their own legitimate copy of minecraft.

this repository exists for research, learning, preservation, and technical exploration of game behavior.

## status

this project is an active work in progress. many systems may be incomplete, experimental, or temporarily inaccurate as parity work continues. correctness is always prioritized over development speed.

## why c#

c# provides a strong balance of performance, safety, tooling, and long term maintainability. it also enables broad platform support while keeping the codebase readable and approachable, which is critical for a parity-focused project.

## contributions

contributions are welcome, especially in areas such as behavior validation, parity testing, documentation, tooling, and investigation of edge cases between java and bedrock mechanics.

if you care about minecraft behaving exactly like minecraft, even on older systems, this project is for you.
