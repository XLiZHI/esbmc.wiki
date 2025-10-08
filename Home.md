`find src -iname *.h -o -iname *.c -o -iname *.cpp -o -iname *.hpp -iname *.hh | grep -v src/ansi-c/cpp | grep -v src/clang-c-frontend/headers/ | grep -v src/c2goto/library/libm/musl | xargs ./clang/bin/clang-format -style=file -i -fallback-style=none`

`find src -iname *.h -o -iname *.c -o -iname *.cpp -o -iname *.hpp -iname *.hh | grep -v src/ansi-c/cpp | grep -v src/clang-c-frontend/headers/ | grep -v src/c2goto/library/libm/musl | xargs .././clang11/bin/clang-format -style=file -i -fallback-style=none`

`find src -iname *.h -o -iname *.c -o -iname *.cpp -o -iname *.hpp -iname *.hh | grep -v src/ansi-c/cpp | grep -v src/clang-c-frontend/headers/ | grep -v src/c2goto/library/libm/musl | xargs .././clang+llvm-11.0.0-x86_64-linux-gnu-ubuntu-20.04/bin/clang-format -style=file -i -fallback-style=none`

`cmake .. -GNinja -DBUILD_TESTING=On -DENABLE_REGRESSION=On $ESBMC_CLANG -DBUILD_STATIC=OFF -DBoolector_DIR=$PWD/../../boolector-release -DENABLE_MATHSAT=Off -DENABLE_YICES=Off -DCVC4_DIR=$PWD/../../cvc4 -DENABLE_BITWUZLA=OFF -DCMAKE_INSTALL_PREFIX:PATH=$PWD/../../release -DESBMC_CHERI_PURECAP_SYSROOT=$HOME/cheri/output/rootfs-riscv64-purecap -DESBMC_CHERI=On -DCMAKE_BUILD_TYPE=Sanitizer -DSANITIZER_TYPE=UBSAN`

`table-generator -f html -d -o $OUT $OLD $NEW`