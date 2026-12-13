.PHONY: all build clean distclean

TARGET = Resume

all: build

build:
	latexmk -pdf -interaction=nonstopmode $(TARGET).tex

clean:
	latexmk -c $(TARGET).tex

distclean:
	latexmk -C $(TARGET).tex
