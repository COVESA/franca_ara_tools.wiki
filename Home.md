## Contents

This wiki will grow over time and provide information on:

- [What is the goal of the faracon tool](https://github.com/GENIVI/franca_ara_tools/wiki/Goal-of-FARACON-tool)
- [How to build the command-line tool from source](https://github.com/GENIVI/franca_ara_tools/wiki/FARACON-Developer-Guide#how-to-build-the-command-line-tool-from-source)
- [How to use the faracon tool from command line](https://github.com/GENIVI/franca_ara_tools/wiki/How-to-use-the-faracon-tool-from-command-line)
- [[How to install the faracon tool in an existing Eclipse instance|How-to-install-the-faracon-tool-in-an-existing-Eclipse-instance]]
- [[How to use the tool within Eclipse|how-to-use-the-tool-in-eclipse]]

Do you see any important topic that is not covered in the wiki? [Open an issue](https://github.com/GENIVI/franca_ara_tools/issues/new) and let us know!

## What is FARACON

FARACON is a tool that uses model-to-model transformation to achieve a compatible code generation on both sides of ARA::COM (the communication layer of AUTOSAR Adaptive) and Franca IDL (an IDL used - among the others - by CommonAPI).

When combined with CommonAPI bindings and ARA::COM runtime, this achieves a runtime translation between ECUs.

The possibility to enable interoperability between heterogeneous systems using model-to-model transformation methods can improve software quality and reduce development time and engineering costs. 

![](https://at.projects.genivi.org/wiki/download/attachments/34963492/FARACON.png?version=1&modificationDate=1574775527000&api=v2)

A clear advantage of following this approach is that there is no need to define the same interface twice in Franca IDL and AUTOSAR ARXML. This reduces errors coming from manual maintaining the service interfaces by having only one source of origin.
