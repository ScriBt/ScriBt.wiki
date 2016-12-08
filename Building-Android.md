* **Jack** was introduced as a **Toolchain** from MarshMallow onwards for **Apps and Frameworks**.
    - Uses a Java VM for compilation of Java Source Code (.java) to '.dex' (**D**alvik **Ex**ecutable) files
    - Recommended for Systems with >8GB RAM.
    - Systems with 4GB RAM can use it too, but it may cause lag during compilation, so using Swap is recommended for such users.

* **Ninja** was introduced from Android Nougat (7.x.x) as an alternative **Build System**.
    - No compatibility requirements.
    - Some features of it are quicker incremental builds, and showing progress of the build on compilation

* Companions for Ninja, which were also introduced in Nougat are...
    - [Kati](https://android.googlesource.com/platform/build/kati/#kati)  
      This is a tool which helps in generation of a .ninja file, in BluePrint Language, which guides through the build process...
    - [Soong](https://android.googlesource.com/platform/build/soong#Soong)
    - [BluePrint](https://android.googlesource.com/platform/build/blueprint/#Blueprint-Build-System)  
    A Language, possible successor of the Makefile Language

So, the ways of building Android are...

* Using **Normal** Build System
    - **with** Jack Toolchain (MarshMallow onwards)
    - **without** Jack Toolchain (Till Nougat)
* Using **Ninja** Build System
    - **with** Jack Toolchain (Nougat onwards)
    - **without** Jack Toolchain (Nougat onwards) - _Reported Non-Working by Users_
