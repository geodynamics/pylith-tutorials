presentations = \
	pylith_v5.pdf

sources = $(presentations:.pdf=.tex)

%.pdf: %.tex
	TEXINPUTS=./:../texmf//: pdflatex --shell-escape $^

default: $(presentations)

.PHONY: clean

again:
	for i in $(sources); do TEXINPUTS=./:../texmf//: pdflatex --shell-escape $$i; done

export:
	for i in $(presentations); do mv $$i pylithtutorial_$$i; done


clean:
	rm -f *.aux *.log *.out *.nav *.snm *.toc *.vrb *~
