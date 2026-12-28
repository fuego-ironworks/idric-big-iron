# All paths refer to caller-supplied checkouts and a separate results directory.
.PHONY: compare avx2 avx512bw controls

compare: avx2 avx512bw

controls:
	@test -n "$(X86)" && test -n "$(IDRIC)" && test -n "$(ITHON)" && test -n "$(OUT)" || \
		{ echo "Set X86, IDRIC, ITHON and OUT to absolute directory paths" >&2; exit 1; }
	@test "$$(git -C "$(X86)" rev-parse HEAD)" = 28b7fdf39400a48db58d588c9298faed67487151
	@test "$$(git -C "$(IDRIC)" rev-parse HEAD)" = e9262d6d39fe7ffe3171781d8c34afd52e9a7817
	@test "$$(git -C "$(ITHON)" rev-parse HEAD)" = 74ab6d6044b07b76a910978437a34a6b5ac6acda
	PYTHONDONTWRITEBYTECODE=1 $(MAKE) -C "$(X86)" h264-luma h264-reference \
		IDRIC_REPO="$(abspath $(IDRIC))" ITHON="$(abspath $(ITHON))/ithon" \
		IDRIC_X86_ARTIFACTS_DIR="$(abspath $(OUT))"

avx2 avx512bw: controls
	PYTHONDONTWRITEBYTECODE=1 PYTHONPATH="$(abspath $(X86))" \
		ITHON_CHECK_RECEIPT="$(abspath $(OUT))/checked-$@.log" \
		"$(ITHON)/ithon" "$(CURDIR)/compare.pi" "$@" \
		"$(OUT)/H264Luma/H264Luma.elf" "$(OUT)/H264Luma/decoded.hex"
