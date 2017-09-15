# Readings and Trainings

* [ [ Read ] Writing Solid code: 125 Suggestions to Improve Your C Program (Chinese 中文) ](https://github.com/euccas/ExpMap/wiki/Read-125_C_Tips)

# C++ Language Notes

## unsigned int types

### unsigned int

```unsigned int``` is an unsigned integer and the compiler decides its bits. The C++ standard requires the minimum range is 0-65535, which is uint16.

Like ```int```, ```unsigned int``` typically is an integer that is fast to manipulate for the current architecture (normally it fits into a register), so it's to be used when a "normal", fast integer is required.

```unsigned``` and ```unsigned int``` are synonymous.

### uint{bit}_t

The uint{bit}_t types are used when you need an exact-width ingeter, such as writing to hardware registers.

- uint64_t: 64bit unsigned integer. Range: 0 - 0xFFFFFFFFFFFFFFFF (2^64-1 18,446,744,073,709, 551,615)
- uint32_t: 32bit unsigned integer. Range: 0 - 0xFFFFFFFF (2^32-1 4,294,967,295)
- uint16_t: 16bit unsigned integer. Range: 0 - 0xFFFF (2^16-1 65,535)
- uint8_t: 8bit unsigned integer. Range: 0 - 0xFF (2^8-1 255)

```unsigned int``` types are cross-platform, but ```uint{bit}_t``` types are not.

## strcpy vs memcpy

- Behavior difference: ```strcpy``` stops when it encounters a ```NULL``` or ```'\0'```
- Performance difference: ```memcpy``` is usually more efficient than ```strcpy```, which must scan the data it copies


***

# MSVC (Microsoft Visual C++) Notes

## Which files need be committed to version control in a MSVC project?

File types should be committed to version control:
- .cpp: source code
- .filters: project file
- .h: source code
- .ico: resource
- .rc: resource script
- .rc2: resource script
- .sln: project file
- .txt: project element
- .vcxproj: project file

File types should NOT be committed to version control:
- .aps: last resource editor state
- .exe: build result
- .idb: build state
- .ipch: build helper
- .lastbuildstate: build helper
- .lib: build result. Can be 3rd party
- .log: build log
- .manifest: build helper. Can be written yourself.
- .obj: build helper
- .pch: build helper
- .pdb: build database
- .res: build helper
- .sdf: intellisense dbase
- .suo: solution user options
- .tlog: build log
- .user: debug settings. Do preserve if just one dev or custom debug settings

Reference: [Stack Overflow: Which Visual C++ file types should be committed to version control?
](https://stackoverflow.com/questions/3922660/which-visual-c-file-types-should-be-committed-to-version-control)



