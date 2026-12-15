<template>
	<section id="home-features" class="pb-4 pt-36 bg-dark-50 features md:pt-24 md:pb-8">
		<div class="container mx-auto">
			<div class="justify-start text-left md:justify-center md:text-center feature-section">
				<AtomsSectionTitle>The most powerful integrated IDE</AtomsSectionTitle>
				<AtomsSectionContent>
					With the power of our integrated IDE, CodeKit will significantly <strong>boost your development efficiency.</strong> <br class="hidden lg:block" />
					The features also provide continuous development and urgent deployment of codes without effort. <br class="hidden lg:block" />
					It is actually just <strong>like your favorite code editor.</strong>
				</AtomsSectionContent>
			</div>
			<div class="grid grid-cols-1 gap-8 my-24 text-left feature-section lg:grid-cols-2 lg:gap-20 lg:my-20">
				<div class="order-2 md:order-1">
					<img v-lazy-load class="md:w-full rounded-2xl shadow-2xl" src="~static/images/ai-modal.png" alt="CodeKit AI Code Generation" />
				</div>
				<div class="flex items-center order-1 align-center md:order-1">
					<div class="flex-1">
						<AtomsSectionSub>Artificial Intelligence</AtomsSectionSub>
						<AtomsSectionTitle>
							AI Code Generation, <br class="hidden md:block" />
							Fix & Optimization
						</AtomsSectionTitle>
						<AtomsSectionContent>CodeKit natively integrates <strong>Google Gemini &amp; OpenAI</strong> to generate, debug, and optimize snippets on the fly — including <strong>1-click &ldquo;Fix with AI&rdquo;</strong> directly from syntax or compile error banners.</AtomsSectionContent>
						<AtomsFeaturesLink />
					</div>
				</div>
			</div>
			<div class="grid grid-cols-1 gap-8 my-24 text-left feature-section lg:grid-cols-2 lg:gap-20 lg:my-20">
				<div class="flex items-center order-1 align-center md:order-1">
					<div class="flex-1">
						<AtomsSectionSub>Editor</AtomsSectionSub>
						<AtomsSectionTitle>
							Directly integrate <br class="hidden md:block" />
							any type of code
						</AtomsSectionTitle>
						<AtomsSectionContent>CodeKit integrates <strong>syntax highlighting</strong>, <strong>autocompletion</strong> with <strong>advanced navigation</strong> of your codes. Truly ideal for both experienced developers and WordPress users who want to add simple codes to their websites. With CodeKit, you can also add your <strong>code for device-specific resolutions</strong> which is perfect for many reasons.</AtomsSectionContent>
						<AtomsFeaturesLink />
					</div>
				</div>
				<div class="order-2 md:order-2">
					<img v-lazy-load class="md:w-full" src="~static/images/feature-1.svg" alt="CodeKit's supported code languages" />
				</div>
			</div>
			<div class="grid grid-cols-1 gap-8 my-24 text-left feature-section lg:grid-cols-2 lg:gap-20 lg:my-20">
				<div class="order-2 md:order-1">
					<img v-lazy-load class="md:w-full" src="~static/images/feature-2.svg" alt="CodeKit's supported code placements" />
				</div>
				<div class="flex items-center order-1 align-center md:order-1">
					<div class="flex-1">
						<AtomsSectionSub>Deployment</AtomsSectionSub>
						<AtomsSectionTitle>
							Place your code <br class="hidden md:block" />
							wherever you want
						</AtomsSectionTitle>
						<AtomsSectionContent>Place snippets via <code>[codekit id=&quot;...&quot;]</code> <strong>Shortcodes</strong>, <strong>Auto-Insert</strong> (Post Content, After Nth Paragraph, and 9 WooCommerce hooks), or target Pages, Post Types, Taxonomies &amp; <strong>Smart Conditional Logic</strong> (URL/Regex, Roles, Devices, Dates &amp; WooCommerce).</AtomsSectionContent>
						<AtomsFeaturesLink />
					</div>
				</div>
			</div>
			<div class="grid grid-cols-1 gap-8 my-24 text-left feature-section lg:grid-cols-2 lg:gap-20 lg:my-20">
				<div class="flex items-center order-1 align-center md:order-1">
					<div class="flex-1">
						<AtomsSectionSub>Code Includes</AtomsSectionSub>
						<AtomsSectionTitle>
							Include your favorite<br class="hidden md:block" />
							tools & frameworks
						</AtomsSectionTitle>
						<AtomsSectionContent>Frameworks, code libraries, icon packs, fonts and much more makes our work easier but it’s not the same case as you try to integrate with your WordPress theme. With Code Includes, you can simply <strong>integrate any type of code through</strong> CDN, External URL, or your other code snippets to one of your code snippet.</AtomsSectionContent>
						<AtomsFeaturesLink />
					</div>
				</div>
				<div class="order-2 md:order-2">
					<img v-lazy-load class="md:w-full" src="~static/images/feature-3.svg" alt="CodeKit's supported code include" />
				</div>
			</div>
			<div class="grid grid-cols-1 gap-8 my-24 text-left feature-section lg:grid-cols-2 lg:gap-20 lg:my-20">
				<div class="order-2 md:order-1">
					<img v-lazy-load class="border rounded-2xl shadow-xl md:w-full border-dark-100" src="~static/images/screenshot-6.png" alt="CodeKit 90-Template Snippet Library" />
				</div>
				<div class="flex items-center order-1 align-center md:order-1">
					<div class="flex-1">
						<AtomsSectionSub>Safety &amp; Productivity</AtomsSectionSub>
						<AtomsSectionTitle>
							Built-in Crash Guard, <br class="hidden md:block" />
							Revisions &amp; 90 Templates
						</AtomsSectionTitle>
						<AtomsSectionContent>Every PHP snippet passes <strong>Pre-Save Syntax Check &amp; Automatic Crash Guard</strong> before touching your live site. Track up to 20 <strong>Code Revisions with Side-by-Side Diffs</strong>, browse <strong>90 tested templates</strong>, and migrate anytime with <strong>Portable JSON Export &amp; Import</strong>.</AtomsSectionContent>
						<AtomsFeaturesLink />
					</div>
				</div>
			</div>
		</div>
	</section>
</template>

<script>
export default {};
</script>

<style lang="scss" scoped>
#home-features {
	margin-top: -300px;
	padding-top: 300px;
	@media (max-width: 414px) {
		margin-top: 0;
		padding-top: 32px;
	}

	a {
		@apply relative;
		&:before {
			content: "";
			width: 100%;
			height: 4px;
			position: absolute;
			bottom: 1px;
			@apply bg-red-500 transition-all;
		}
	}
}
</style>
