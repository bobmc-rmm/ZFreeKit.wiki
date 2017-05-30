Welcome to the ZFreeKit wiki!  This project was setup to fix QT2.  QT2 makes heavy use of templates compiled with GCC 3.0 and QValueStack failed compilation on Debian 8.8 which has GCC-4.9.2. I repaired QValueStack by wrapping std::stack and adjusting several C++ source files to account for the slight difference in semantics.

The client was happy to report that everything worked as expected.
