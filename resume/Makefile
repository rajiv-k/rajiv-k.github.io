TEX := rajiv-kushwaha.tex
PDF := $(TEX:.tex=.pdf)

.PHONY: all clean

all: $(PDF)

$(PDF): $(TEX)
	pdflatex $(TEX)

clean:
	rm -f *.aux *.log *.out *.synctex.gz *.fls *.fdb_latexmk *.pdf
