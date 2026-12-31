# SPDX-License-Identifier: Apache-2.0 OR MIT
#
#   make            - build the program
#   make test       - run all tests
#   make man        - check the manual page against aipay --help
#   make install    - install aipay and its manual page under PREFIX
#   make uninstall  - remove what install put there
#   make man-check  - install into an empty folder, check the page there

PREFIX  ?= /usr/local
BINDIR  ?= $(PREFIX)/bin
MANDIR  ?= $(PREFIX)/share/man/man1
INSTALL ?= install

.PHONY: all test man install uninstall man-check

all:
	cargo build --release --bin aipay

test:
	cargo test

# The page man/aipay.1 is written by hand, as aipay reads its own arguments.
man:
	cargo test --test man

install: all
	$(INSTALL) -d "$(DESTDIR)$(BINDIR)" "$(DESTDIR)$(MANDIR)"
	$(INSTALL) -m 755 target/release/aipay "$(DESTDIR)$(BINDIR)/aipay"
	$(INSTALL) -m 644 man/aipay.1 "$(DESTDIR)$(MANDIR)/aipay.1"

uninstall:
	rm -f "$(DESTDIR)$(BINDIR)/aipay" "$(DESTDIR)$(MANDIR)/aipay.1"

man-check:
	rm -rf target/stage
	$(MAKE) DESTDIR=target/stage PREFIX=/usr install
	./scripts/check-man.sh target/stage/usr
