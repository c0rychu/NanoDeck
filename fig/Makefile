# Turns each PNG here into a WebP for the README. Run `make` in fig/.
# The PNGs are originals and stay out of git (.gitignore); commit the WebPs.
# A WebP is redone only when its PNG is newer.

WEBPS := $(patsubst %.png,%.webp,$(wildcard *.png))

all: $(WEBPS)

# Quality 95 keeps small text crisp at about a seventh of the PNG's size.
# -sharp_yuv keeps coloured edges sharp; -alpha_q 100 keeps the window shadow.
%.webp: %.png
	cwebp -quiet -q 95 -sharp_yuv -m 6 -alpha_q 100 $< -o $@
	@echo "$@: $$(( $$(stat -f %z $@) / 1024 )) KB"
