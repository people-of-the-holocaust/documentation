MAIN := main
ARTIFACTS := artifacts
PDF := $(MAIN).pdf

.PHONY: all force clean distclean

all: force $(PDF)

force:

$(ARTIFACTS):
	mkdir -p $(ARTIFACTS)

$(PDF): $(MAIN).tex | $(ARTIFACTS)
	rm -f ./$(PDF)
	latexmk -pdf -interaction=nonstopmode -file-line-error -synctex=1 -outdir=$(ARTIFACTS) $(MAIN).tex
	cp $(ARTIFACTS)/$(PDF) ./$(PDF)

clean:
	latexmk -c -outdir=$(ARTIFACTS) $(MAIN).tex
	rm -f $(MAIN).aux $(MAIN).log $(MAIN).out $(MAIN).toc $(MAIN).fls $(MAIN).fdb_latexmk $(MAIN).synctex.gz ./$(MAIN).pdf

distclean: clean
	rm -f ./$(PDF)
	rm -rf $(ARTIFACTS)
