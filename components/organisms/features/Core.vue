<template>
	<section id="core" class="relative py-16 overflow-hidden text-left bg-dark-50 sm:py-18 md:py-24">
		<div class="container mx-auto">
			<div class="section-title">
				<AtomsSectionSub>Core Features</AtomsSectionSub>
				<AtomsSectionTitle>
					Natively integrated IDE <br class="hidden md:block" />
					on your WordPress Admin
				</AtomsSectionTitle>
			</div>

			<div class="flex flex-col lg:flex-row lg:gap-24">
				<div class="flex-1">
					<div class="feature-wrapper">
						<div class="my-10 text-white feature-block">
							<h3 class="flex items-center text-[22px] font-semibold tracking-tight text-dark-700">
								<svg class="inline-flex mr-2" xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="currentColor" stroke-width="2" display="block" aria-hidden="true">
									<path fill-rule="evenodd" clip-rule="evenodd" d="M11.372.19c.38-.253.875-.253 1.256 0L23.492 7.4c.317.21.508.565.508.946v7.308c0 .38-.19.736-.508.947l-10.864 7.21c-.38.252-.875.252-1.256 0L.508 16.6A1.136 1.136 0 010 15.654V8.346c0-.38.19-.736.508-.947L11.372.19zm-9.1 10.273v3.058l2.288-1.54-2.288-1.518zm4.337 2.878L3.18 15.648l7.684 5.1v-4.583L6.61 13.341zm6.527 2.824v4.582l7.684-5.1-3.43-2.306-4.254 2.824zm6.303-4.183l2.29 1.54v-3.06l-2.29 1.52zm1.371-3.636l-3.41 2.263-4.264-2.868V3.253l7.674 5.093zm-9.946-5.093V7.74l-4.263 2.868L3.19 8.346l7.674-5.093zM12 9.715l-3.35 2.254L12 14.192l3.35-2.223L12 9.715z" />
								</svg>
								Wide-range of language support
							</h3>
							<p class="mt-2 text-[18px] leading-relaxed text-dark-600">CodeKit supports <strong>9 languages &amp; preprocessors</strong> in one plugin — CSS, SCSS, JavaScript, HTML, and PHP in Free, plus LESS, Stylus, CoffeeScript, and PUG in PRO — all compiled into clean native files without fragile <code>eval()</code>.</p>
						</div>
						<div class="my-10 text-white feature-block">
							<h4 class="flex items-center text-[22px] font-semibold tracking-tight text-dark-700">
								<svg class="inline-flex mr-2" xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" display="block" aria-hidden="true">
									<rect x="2" y="4" width="20" height="16" rx="2" />
									<rect x="13" y="13" width="9" height="7" rx="2" stroke="#c33030" />
								</svg>
								Device specific development
							</h4>
							<p class="mt-2 text-[18px] leading-relaxed text-dark-600">Still not tired of writing media queries? Give it a try to editor device tabs for device-specific development. They are pre-configured according to the standards but you can always change it in the settings.</p>
						</div>
						<div class="my-10 text-white feature-block">
							<h4 class="flex items-center text-[22px] font-semibold tracking-tight text-dark-700">
								<svg class="inline-flex mr-2" xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" display="block" aria-hidden="true">
									<path d="M12 22s8-4 8-10V5l-8-3-8 3v7c0 6 8 10 8 10z" stroke="#c33030" />
									<path d="m9 12 2 2 4-4" />
								</svg>
								PHP Syntax Check &amp; Crash Guard
							</h4>
							<p class="mt-2 text-[18px] leading-relaxed text-dark-600">Validate PHP syntax before saving and auto-pause fatal snippets automatically with Safe Mode recovery — never get locked out of your WordPress dashboard by a typo.</p>
						</div>
					</div>
				</div>
				<div class="flex-1">
					<div class="my-0 text-white md:my-10 feature-block">
						<h4 class="flex items-center text-[22px] font-semibold tracking-tight text-dark-700">
							<svg class="inline-flex mr-2" xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" display="block" aria-hidden="true">
								<rect x="3" y="3" width="7" height="7" rx="1" stroke="#c33030" />
								<rect x="3" y="14" width="7" height="7" rx="1" />
								<rect x="14" y="3" width="7" height="7" rx="1" />
								<rect x="14" y="14" width="7" height="7" rx="1" stroke="#c33030" />
							</svg>
							Basic code deployment
						</h4>
						<p class="mt-2 text-[18px] leading-relaxed text-dark-600">Sometimes all we want to deploy a simple code block to single page. This is where Code Locations come in to play. Easily select the location/page and deploy your code.</p>
					</div>

					<div class="my-10 text-white feature-block">
						<h4 class="flex items-center text-[22px] font-semibold tracking-tight text-dark-700">
							<svg class="inline-flex mr-2" xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" display="block" aria-hidden="true">
								<path d="M16.474 5.408l2.118 2.117m-.756-3.982L12.109 9.27a2.118 2.118 0 00-.58 1.082L11 13l2.648-.53c.41-.082.786-.283 1.082-.579l5.727-5.727a1.853 1.853 0 10-2.621-2.621z" />
								<path d="M19 15v3a2 2 0 01-2 2H6a2 2 0 01-2-2V7a2 2 0 012-2h3" stroke="#c33030" />
							</svg>
							Customizable IDE
						</h4>
						<p class="mt-2 text-[18px] leading-relaxed text-dark-600">Customize your integrated IDE with Code Folding, Smart Autocomplete Hints (CSS, SCSS, JS, HTML &amp; WordPress PHP), Auto-Closing Tags, Emmet abbreviations, themes, and typography to match your local workflow.</p>
					</div>

					<div class="my-10 text-white feature-block">
						<h4 class="flex items-center text-[22px] font-semibold tracking-tight text-dark-700">
							<svg class="inline-flex mr-2" xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" display="block" aria-hidden="true">
								<path d="M4 19.5A2.5 2.5 0 0 1 6.5 17H20" />
								<path d="M6.5 2H20v20H6.5A2.5 2.5 0 0 1 4 19.5v-15A2.5 2.5 0 0 1 6.5 2z" stroke="#c33030" />
							</svg>
							Embedded Snippet Library
						</h4>
						<p class="mt-2 text-[18px] leading-relaxed text-dark-600">Browse 90 production-ready templates (15 Free starter + 75 PRO WooCommerce, SEO, Performance &amp; Security snippets) with 1-click Draft install.</p>
					</div>
				</div>
			</div>

			<div class="grid grid-cols-1 gap-6 mt-6 md:grid-cols-3 screenshots">
				<button
					v-for="(shot, index) in screenshots"
					:key="shot.src"
					type="button"
					class="flex flex-col h-full overflow-hidden text-left transition-all rounded-sm cursor-pointer image-box screenshot group hover:border-red-300 hover:shadow-md focus:outline-none focus:ring-2 focus:ring-red-500"
					:aria-label="'Inspect screenshot: ' + shot.caption"
					@click="openLightbox(index)"
				>
					<div class="relative w-full h-48 sm:h-52 overflow-hidden rounded-sm bg-dark-50 border border-dark-100">
						<img
							:src="shot.thumb"
							:alt="shot.alt"
							class="w-full h-full object-cover object-top transition-transform duration-200 transform group-hover:scale-[1.02]"
						/>
						<span class="lightbox-zoom-badge" aria-hidden="true">
							<svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
								<circle cx="11" cy="11" r="8" />
								<line x1="21" y1="21" x2="16.65" y2="16.65" />
								<line x1="11" y1="8" x2="11" y2="14" />
								<line x1="8" y1="11" x2="14" y2="11" />
							</svg>
						</span>
					</div>
					<span class="caption-label">{{ shot.caption }}</span>
				</button>
			</div>
		</div>

		<dialog
			ref="lightboxDialog"
			closedby="any"
			aria-labelledby="lightbox-caption"
			class="lightbox-dialog"
			@keydown="onLightboxKeydown"
			@close="onLightboxClose"
		>
			<div v-if="activeShot" class="w-full bg-dark-950 text-white rounded-lg shadow-2xl border border-white border-opacity-10 overflow-hidden">
				<div class="flex items-center justify-between gap-4 px-4 py-3 border-b border-white border-opacity-10">
					<h1 id="lightbox-caption" class="text-sm font-medium text-gray-100 sm:text-base m-0">
						{{ activeShot.caption }}
					</h1>
					<div class="flex items-center gap-3 shrink-0">
						<span class="text-xs font-medium text-gray-400 tabular-nums">
							{{ activeIndex + 1 }} / {{ screenshots.length }}
						</span>
						<button
							type="button"
							autofocus
							aria-label="Close gallery"
							class="flex items-center justify-center w-8 h-8 text-xl leading-none text-gray-300 transition rounded hover:text-white hover:bg-white hover:bg-opacity-10 focus:outline-none focus:ring-2 focus:ring-red-500"
							@click="closeLightbox"
						>
							&times;
						</button>
					</div>
				</div>

				<div class="relative flex items-center justify-center bg-black p-2 sm:p-4">
					<button
						type="button"
						aria-label="Previous screenshot"
						class="lightbox-nav lightbox-prev"
						@click="prevShot"
					>
						<svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
							<polyline points="15 18 9 12 15 6" />
						</svg>
					</button>

					<img
						:src="activeShot.src"
						:alt="activeShot.alt"
						class="block max-w-full max-h-[76vh] w-auto h-auto mx-auto rounded shadow-lg select-none"
					/>

					<button
						type="button"
						aria-label="Next screenshot"
						class="lightbox-nav lightbox-next"
						@click="nextShot"
					>
						<svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
							<polyline points="9 18 15 12 9 6" />
						</svg>
					</button>
				</div>
			</div>
		</dialog>
	</section>
</template>

<script>
export default {
	data() {
		return {
			activeIndex: null,
			pressedOutside: false,
			screenshots: [
				{
					thumb: require("~/static/images/screenshot-1.png"),
					src: "/images/screenshot-1.png",
					alt: "CodeKit All Codes overview screen",
					caption: "All Codes & quick shortcode copy"
				},
				{
					thumb: require("~/static/images/screenshot-2.png"),
					src: "/images/screenshot-2.png",
					alt: "CodeKit IDE code editor and breakpoint tabs",
					caption: "IDE code editor & breakpoint tabs"
				},
				{
					thumb: require("~/static/images/screenshot-3.png"),
					src: "/images/screenshot-3.png",
					alt: "CodeKit Smart Conditional Logic builder",
					caption: "Smart Conditional Logic builder"
				},
				{
					thumb: require("~/static/images/screenshot-4.png"),
					src: "/images/screenshot-4.png",
					alt: "CodeKit Shortcode and WooCommerce Auto-Insert placement",
					caption: "Shortcode & WooCommerce Auto-Insert"
				},
				{
					thumb: require("~/static/images/screenshot-5.png"),
					src: "/images/screenshot-5.png",
					alt: "CodeKit Code Revisions and Side-by-Side Diff viewer",
					caption: "Code Revisions & side-by-side diff"
				},
				{
					thumb: require("~/static/images/screenshot-6.png"),
					src: "/images/screenshot-6.png",
					alt: "CodeKit 90-Template Snippet Library",
					caption: "90-Template Snippet Library"
				}
			]
		};
	},
	computed: {
		activeShot() {
			if (this.activeIndex === null) return null;
			return this.screenshots[this.activeIndex] || null;
		}
	},
	mounted() {
		const dialog = this.$refs.lightboxDialog;
		if (!dialog || typeof HTMLDialogElement === "undefined") return;
		if (!("closedBy" in HTMLDialogElement.prototype)) {
			dialog.addEventListener("pointerdown", this.handleFallbackPointerDown);
			dialog.addEventListener("pointerup", this.handleFallbackPointerUp);
		}
	},
	beforeDestroy() {
		const dialog = this.$refs.lightboxDialog;
		if (!dialog) return;
		dialog.removeEventListener("pointerdown", this.handleFallbackPointerDown);
		dialog.removeEventListener("pointerup", this.handleFallbackPointerUp);
	},
	methods: {
		openLightbox(index) {
			this.activeIndex = index;
			const dialog = this.$refs.lightboxDialog;
			if (!dialog) return;
			if (typeof dialog.showModal === "function" && !dialog.open) {
				dialog.showModal();
			}
		},
		closeLightbox() {
			const dialog = this.$refs.lightboxDialog;
			if (dialog && dialog.open) {
				dialog.close();
			} else {
				this.activeIndex = null;
			}
		},
		onLightboxClose() {
			this.activeIndex = null;
		},
		prevShot() {
			if (this.activeIndex === null) return;
			this.activeIndex = (this.activeIndex - 1 + this.screenshots.length) % this.screenshots.length;
		},
		nextShot() {
			if (this.activeIndex === null) return;
			this.activeIndex = (this.activeIndex + 1) % this.screenshots.length;
		},
		onLightboxKeydown(event) {
			if (event.key === "ArrowLeft") {
				event.preventDefault();
				this.prevShot();
			} else if (event.key === "ArrowRight") {
				event.preventDefault();
				this.nextShot();
			}
		},
		isOutsideDialog(event, dialog) {
			const r = dialog.getBoundingClientRect();
			return event.clientX < r.left || event.clientX > r.right || event.clientY < r.top || event.clientY > r.bottom;
		},
		handleFallbackPointerDown(event) {
			const dialog = this.$refs.lightboxDialog;
			if (!dialog) return;
			this.pressedOutside = this.isOutsideDialog(event, dialog);
		},
		handleFallbackPointerUp(event) {
			const dialog = this.$refs.lightboxDialog;
			if (!dialog) return;
			if (this.pressedOutside && this.isOutsideDialog(event, dialog)) {
				this.closeLightbox();
			}
			this.pressedOutside = false;
		}
	}
};
</script>

<style lang="scss" scoped>
.screenshots {
	.screenshot {
		@apply bg-white rounded-sm p-3 border border-dark-100 text-center;
	}
	.caption-label {
		@apply text-sm text-dark-500 flex mt-3 italic justify-center;
	}
	.lightbox-zoom-badge {
		position: absolute;
		right: 8px;
		bottom: 8px;
		display: inline-flex;
		align-items: center;
		justify-content: center;
		width: 28px;
		height: 28px;
		border-radius: 9999px;
		background: rgba(15, 23, 42, 0.72);
		color: #ffffff;
		opacity: 0;
		transition: opacity 0.15s ease;
	}
	.screenshot:hover .lightbox-zoom-badge,
	.screenshot:focus-visible .lightbox-zoom-badge {
		opacity: 1;
	}
}

dialog.lightbox-dialog {
	padding: 0;
	border: none;
	background: transparent;
	width: min(94vw, 1140px);
	max-width: min(94vw, 1140px);
	max-height: 92vh;
	margin: auto;
	overflow: visible;
}

dialog.lightbox-dialog[open] {
	display: flex;
	flex-direction: column;
	align-items: center;
	justify-content: center;
}

dialog.lightbox-dialog:modal {
	overscroll-behavior: contain;
}

dialog.lightbox-dialog::backdrop {
	background-color: rgba(12, 12, 12, 0.88);
	backdrop-filter: blur(4px);
	overflow: hidden;
	overscroll-behavior: contain;
}

.lightbox-nav {
	position: absolute;
	top: 50%;
	transform: translateY(-50%);
	z-index: 2;
	display: inline-flex;
	align-items: center;
	justify-content: center;
	width: 40px;
	height: 40px;
	border-radius: 9999px;
	background: rgba(15, 23, 42, 0.78);
	color: #ffffff;
	border: 1px solid rgba(255, 255, 255, 0.16);
	transition: background-color 0.15s ease, transform 0.15s ease;

	&:hover {
		background: rgba(219, 64, 64, 0.92);
	}
	&:focus-visible {
		outline: 2px solid #db4040;
		outline-offset: 2px;
	}
}

.lightbox-prev {
	left: 12px;
}

.lightbox-next {
	right: 12px;
}
</style>
