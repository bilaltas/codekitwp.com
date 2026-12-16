<template>
	<main id="pricing">
		<OrganismsPricingHero />
		<div class="relative pb-28">
			<div class="container">
				<div class="flex flex-col items-center justify-center mb-10">
					<div class="inline-flex p-1 border-2 rounded-sm bg-dark-50 border-dark-200" role="tablist" aria-label="Billing cycle">
						<button
							type="button"
							role="tab"
							:aria-selected="billingCycle === 'annual'"
							@click="billingCycle = 'annual'"
							:class="billingCycle === 'annual' ? 'bg-dark-800 text-white shadow-sm' : 'text-dark-600 hover:text-dark-800'"
							class="px-6 py-2.5 text-sm font-semibold transition-all rounded-sm focus:outline-none"
						>
							Annual
						</button>
						<button
							type="button"
							role="tab"
							:aria-selected="billingCycle === 'lifetime'"
							@click="billingCycle = 'lifetime'"
							:class="billingCycle === 'lifetime' ? 'bg-red-500 text-white shadow-sm' : 'text-dark-600 hover:text-dark-800'"
							class="px-6 py-2.5 text-sm font-semibold transition-all rounded-sm focus:outline-none"
						>
							Lifetime (One-Time)
							<span class="ml-1.5 px-1.5 py-0.5 text-[10px] font-bold uppercase rounded-sm" :class="billingCycle === 'lifetime' ? 'bg-white text-red-500' : 'bg-red-100 text-red-600'">Pay Once</span>
						</button>
					</div>
					<p class="mt-3 text-sm text-dark-500">
						Try PRO free for <strong>7 days (no credit card required)</strong> inside the plugin or below — plus a <strong>7-day money-back guarantee</strong>.
					</p>
				</div>

				<div class="grid flex-col items-stretch grid-cols-1 gap-4 text-sm lg:gap-8 md:grid-cols-2 lg:grid-cols-3 lg:space-y-0">
					<!-- Single Site -->
					<div class="border-2 border-dark-200 rounded-sm shadow-sm flex flex-col px-12 pt-12 pb-12 lg:pt-14 lg:pb-[5.25rem] lg:px-8">
						<h2 class="mb-2 font-semibold tracking-wide text-center uppercase text-dark-800">Single Site</h2>
						<dl class="flex flex-col items-center mb-auto text-dark-800">
							<div class="mb-6">
								<dt class="sr-only">Price</dt>
								<dd class="text-base font-medium text-dark-400">
									<span class="flex items-center justify-center mt-3">
										<span class="mx-3 text-[50px] font-bold tracking-tight text-dark-800">{{ billingCycle === 'lifetime' ? '$129' : '$49' }}</span>
										<span class="text-dark-800">USD</span>
									</span>
									<span class="block mt-4 text-sm font-normal text-center">{{ billingCycle === 'lifetime' ? '(one-time payment)' : '(per year)' }}</span>
								</dd>
							</div>
							<div class="space-y-4 text-[17px]">
								<dt class="sr-only">Features</dt>
								<dd class="flex items-center font-bold">
									<svg width="12" height="8" fill="none" class="mr-3 text-teal-400">
										<path d="M1.5 4.5l2.236 2.236a1 1 0 001.467-.056L10.5.5" stroke="currentColor" stroke-width="1.5" stroke-linejoin="round"></path>
									</svg>
									All Pro Features +
								</dd>
								<dd class="flex items-center">
									<svg width="12" height="8" fill="none" class="mr-3 text-teal-400">
										<path d="M1.5 4.5l2.236 2.236a1 1 0 001.467-.056L10.5.5" stroke="currentColor" stroke-width="1.5" stroke-linejoin="round"></path>
									</svg>
									License for 1 Website
								</dd>
								<dd class="flex items-center">
									<svg width="12" height="8" fill="none" class="mr-3 text-teal-400">
										<path d="M1.5 4.5l2.236 2.236a1 1 0 001.467-.056L10.5.5" stroke="currentColor" stroke-width="1.5" stroke-linejoin="round"></path>
									</svg>
									{{ billingCycle === 'lifetime' ? 'Lifetime Updates' : 'Updates for 1 Year' }}
								</dd>
								<dd class="flex items-center">
									<svg width="12" height="8" fill="none" class="mr-3 text-teal-400">
										<path d="M1.5 4.5l2.236 2.236a1 1 0 001.467-.056L10.5.5" stroke="currentColor" stroke-width="1.5" stroke-linejoin="round"></path>
									</svg>
									Priority Email Support
								</dd>
							</div>
						</dl>
						<a
							:href="'https://checkout.freemius.com/mode/dialog/plugin/7183/plan/12313/licenses/1/billing_cycle/' + billingCycle + '/'"
							class="block p-3 mx-auto mt-8 text-base font-semibold text-center text-white transition-all rounded-sm bg-dark-400 sm:mt-10 lg:mt-12 w-60 hover:bg-dark-800 focus:outline-none"
							@click.prevent="openPopup('1')"
						>Get this package</a>
						<a
							href="https://checkout.freemius.com/mode/dialog/plugin/7183/plan/12313/licenses/1/?trial=free"
							class="block mt-3 text-xs font-medium text-center underline text-dark-500 hover:text-dark-800"
							@click.prevent="openPopup('1', true)"
						>Or start 7-day free trial</a>
					</div>

					<!-- 5 Sites -->
					<div class="border-2 border-dark-200 rounded-sm shadow-sm flex flex-col px-12 pt-12 pb-12 lg:pt-14 lg:pb-[5.25rem] lg:px-8">
						<h2 class="mb-2 font-semibold tracking-wide text-center uppercase text-dark-800">Up to 5 Sites</h2>
						<dl class="flex flex-col items-center mb-auto text-dark-800">
							<div class="mb-6">
								<dt class="sr-only">Price</dt>
								<dd class="text-base font-medium text-dark-400">
									<span class="flex items-center justify-center mt-3">
										<span class="mx-3 text-[50px] font-bold tracking-tight text-dark-800">{{ billingCycle === 'lifetime' ? '$229' : '$89' }}</span>
										<span class="text-dark-800">USD</span>
									</span>
									<span class="block mt-4 text-sm font-normal text-center">{{ billingCycle === 'lifetime' ? '(one-time payment)' : '(per year)' }}</span>
								</dd>
							</div>
							<div class="space-y-4 text-[17px]">
								<dt class="sr-only">Features</dt>
								<dd class="flex items-center font-bold">
									<svg width="12" height="8" fill="none" class="mr-3 text-teal-400">
										<path d="M1.5 4.5l2.236 2.236a1 1 0 001.467-.056L10.5.5" stroke="currentColor" stroke-width="1.5" stroke-linejoin="round"></path>
									</svg>
									All Pro Features +
								</dd>
								<dd class="flex items-center">
									<svg width="12" height="8" fill="none" class="mr-3 text-teal-400">
										<path d="M1.5 4.5l2.236 2.236a1 1 0 001.467-.056L10.5.5" stroke="currentColor" stroke-width="1.5" stroke-linejoin="round"></path>
									</svg>
									License for 5 Websites
								</dd>
								<dd class="flex items-center">
									<svg width="12" height="8" fill="none" class="mr-3 text-teal-400">
										<path d="M1.5 4.5l2.236 2.236a1 1 0 001.467-.056L10.5.5" stroke="currentColor" stroke-width="1.5" stroke-linejoin="round"></path>
									</svg>
									{{ billingCycle === 'lifetime' ? 'Lifetime Updates' : 'Updates for 1 Year' }}
								</dd>
								<dd class="flex items-center">
									<svg width="12" height="8" fill="none" class="mr-3 text-teal-400">
										<path d="M1.5 4.5l2.236 2.236a1 1 0 001.467-.056L10.5.5" stroke="currentColor" stroke-width="1.5" stroke-linejoin="round"></path>
									</svg>
									Priority Email Support
								</dd>
							</div>
						</dl>
						<a
							:href="'https://checkout.freemius.com/mode/dialog/plugin/7183/plan/12313/licenses/5/billing_cycle/' + billingCycle + '/'"
							class="block p-3 mx-auto mt-8 text-base font-semibold text-center text-white transition-all rounded-sm bg-dark-400 sm:mt-10 lg:mt-12 w-60 hover:bg-dark-800 focus:outline-none"
							@click.prevent="openPopup('5')"
						>Get this package</a>
						<a
							href="https://checkout.freemius.com/mode/dialog/plugin/7183/plan/12313/licenses/5/?trial=free"
							class="block mt-3 text-xs font-medium text-center underline text-dark-500 hover:text-dark-800"
							@click.prevent="openPopup('5', true)"
						>Or start 7-day free trial</a>
					</div>

					<!-- Unlimited Websites -->
					<div class="relative border-2 border-red-500 rounded-sm shadow-sm flex flex-col px-12 pt-12 pb-12 lg:pt-14 lg:pb-[5.25rem] lg:px-8">
						<span class="absolute top-0 px-4 py-1 text-xs font-bold tracking-wider text-white uppercase transform -translate-x-1/2 -translate-y-1/2 bg-red-500 rounded-full left-1/2">Best Value</span>
						<h2 class="mb-2 font-semibold tracking-wide text-center text-red-500 uppercase">Unlimited Websites</h2>
						<dl class="flex flex-col items-center mb-auto text-dark-800">
							<div class="mb-6">
								<dt class="sr-only">Price</dt>
								<dd class="text-base font-medium text-dark-400">
									<span class="flex items-center justify-center mt-3">
										<span class="mx-3 text-[50px] font-bold tracking-tight text-dark-800">{{ billingCycle === 'lifetime' ? '$349' : '$149' }}</span>
										<span class="text-dark-800">USD</span>
									</span>
									<span class="block mt-4 text-sm font-normal text-center">{{ billingCycle === 'lifetime' ? '(one-time payment)' : '(per year)' }}</span>
								</dd>
							</div>
							<div class="space-y-4 text-[17px]">
								<dt class="sr-only">Features</dt>
								<dd class="flex items-center font-bold">
									<svg width="12" height="8" fill="none" class="mr-3 text-teal-400">
										<path d="M1.5 4.5l2.236 2.236a1 1 0 001.467-.056L10.5.5" stroke="currentColor" stroke-width="1.5" stroke-linejoin="round"></path>
									</svg>
									All Pro Features +
								</dd>
								<dd class="flex items-center">
									<svg width="12" height="8" fill="none" class="mr-3 text-teal-400">
										<path d="M1.5 4.5l2.236 2.236a1 1 0 001.467-.056L10.5.5" stroke="currentColor" stroke-width="1.5" stroke-linejoin="round"></path>
									</svg>
									License for Unlimited Websites
								</dd>
								<dd class="flex items-center">
									<svg width="12" height="8" fill="none" class="mr-3 text-teal-400">
										<path d="M1.5 4.5l2.236 2.236a1 1 0 001.467-.056L10.5.5" stroke="currentColor" stroke-width="1.5" stroke-linejoin="round"></path>
									</svg>
									{{ billingCycle === 'lifetime' ? 'Lifetime Updates' : 'Updates for 1 Year' }}
								</dd>
								<dd class="flex items-center">
									<svg width="12" height="8" fill="none" class="mr-3 text-teal-400">
										<path d="M1.5 4.5l2.236 2.236a1 1 0 001.467-.056L10.5.5" stroke="currentColor" stroke-width="1.5" stroke-linejoin="round"></path>
									</svg>
									Priority Email Support
								</dd>
							</div>
						</dl>
						<a
							:href="'https://checkout.freemius.com/mode/dialog/plugin/7183/plan/12313/licenses/unlimited/billing_cycle/' + billingCycle + '/'"
							class="block p-3 mx-auto mt-8 text-base font-semibold text-center text-white transition-all bg-red-500 rounded-sm sm:mt-10 lg:mt-12 w-60 hover:bg-dark-800 focus:outline-none"
							@click.prevent="openPopup('unlimited')"
						>Get this package</a>
						<a
							href="https://checkout.freemius.com/mode/dialog/plugin/7183/plan/12313/licenses/unlimited/?trial=free"
							class="block mt-3 text-xs font-medium text-center underline text-dark-500 hover:text-dark-800"
							@click.prevent="openPopup('unlimited', true)"
						>Or start 7-day free trial</a>
					</div>
				</div>

				<div class="max-w-4xl p-6 mx-auto mt-12 border rounded-sm bg-white border-dark-200">
					<h3 class="mb-4 text-base font-semibold text-center uppercase tracking-wide text-dark-800">Everything Included in CodeKit PRO</h3>
					<ul class="grid grid-cols-1 gap-3 text-sm md:grid-cols-2 lg:grid-cols-3 text-dark-700">
						<li class="flex items-center">
							<svg width="12" height="8" fill="none" class="mr-2.5 flex-shrink-0 text-teal-400"><path d="M1.5 4.5l2.236 2.236a1 1 0 001.467-.056L10.5.5" stroke="currentColor" stroke-width="1.5" stroke-linejoin="round"></path></svg>
							AI Code Assistant (Gemini &amp; OpenAI + 1-Click Fix)
						</li>
						<li class="flex items-center">
							<svg width="12" height="8" fill="none" class="mr-2.5 flex-shrink-0 text-teal-400"><path d="M1.5 4.5l2.236 2.236a1 1 0 001.467-.056L10.5.5" stroke="currentColor" stroke-width="1.5" stroke-linejoin="round"></path></svg>
							Shortcodes &amp; WooCommerce Auto-Insert (9 Hooks)
						</li>
						<li class="flex items-center">
							<svg width="12" height="8" fill="none" class="mr-2.5 flex-shrink-0 text-teal-400"><path d="M1.5 4.5l2.236 2.236a1 1 0 001.467-.056L10.5.5" stroke="currentColor" stroke-width="1.5" stroke-linejoin="round"></path></svg>
							Smart Conditional Logic (AND/OR Rules)
						</li>
						<li class="flex items-center">
							<svg width="12" height="8" fill="none" class="mr-2.5 flex-shrink-0 text-teal-400"><path d="M1.5 4.5l2.236 2.236a1 1 0 001.467-.056L10.5.5" stroke="currentColor" stroke-width="1.5" stroke-linejoin="round"></path></svg>
							75+ PRO Snippet Library Templates
						</li>
						<li class="flex items-center">
							<svg width="12" height="8" fill="none" class="mr-2.5 flex-shrink-0 text-teal-400"><path d="M1.5 4.5l2.236 2.236a1 1 0 001.467-.056L10.5.5" stroke="currentColor" stroke-width="1.5" stroke-linejoin="round"></path></svg>
							Code Revisions, Diff Viewer &amp; 1-Click Restore
						</li>
						<li class="flex items-center">
							<svg width="12" height="8" fill="none" class="mr-2.5 flex-shrink-0 text-teal-400"><path d="M1.5 4.5l2.236 2.236a1 1 0 001.467-.056L10.5.5" stroke="currentColor" stroke-width="1.5" stroke-linejoin="round"></path></svg>
							Portable JSON Export/Import &amp; 4 Extra Preprocessors
						</li>
					</ul>
				</div>

				<div class="max-w-3xl p-5 mx-auto mt-6 text-center border rounded-sm bg-dark-50 border-dark-200">
					<p class="text-sm text-dark-700">
						<strong>7-Day Free Trial (No Credit Card Required)</strong> &bull; <strong>7-Day Money-Back Guarantee</strong>
						<span class="block mt-1 text-dark-500">Existing active subscribers keep their legacy renewal price automatically.</span>
					</p>
				</div>
			</div>
		</div>
		<OrganismsPricingTestimonial />
		<OrganismsFAQ />
		<OrganismsCTA />
	</main>
</template>

<script>
export default {
	data() {
		return {
			handler: null,
			billingCycle: "annual"
		};
	},
	head() {
		return {
			title: "Pricing",
			meta: [
				{
					hid: "description",
					name: "description",
					content: "Simple license options for Single Site, 5 Sites, and Unlimited Agency sites. Annual or Lifetime plans with a 7-day free trial and 7-day money-back guarantee."
				},
				{
					hid: "twitter:description",
					name: "twitter:description",
					content: "Simple license options for Single Site, 5 Sites, and Unlimited Agency sites. Annual or Lifetime plans with a 7-day free trial and 7-day money-back guarantee."
				},
				{
					hid: "og:description",
					property: "og:description",
					content: "Simple license options for Single Site, 5 Sites, and Unlimited Agency sites. Annual or Lifetime plans with a 7-day free trial and 7-day money-back guarantee."
				}
			],
			script: [
				{
					type: "module",
					src: "https://ajax.googleapis.com/ajax/libs/jquery/3.5.1/jquery.min.js"
				}
			]
		};
	},
	mounted() {
		if (this.$route.query.billing === "lifetime") {
			this.billingCycle = "lifetime";
		}

		setTimeout(() => {
			const fsPopupScript = document.createElement("script");
			const date = new Date();
			const cacheKiller = date.getFullYear() + "-" + date.getMonth() + "-" + date.getDate() + " " + date.getHours();

			fsPopupScript.type = "text/javascript";
			fsPopupScript.src = "https://checkout.freemius.com/checkout.min.js?ck=" + cacheKiller;
			fsPopupScript.onload = () => {
				(() => {
					// eslint-disable-next-line
					this.handler = FS.Checkout.configure({
						plugin_id: "7183",
						plan_id: "12313",
						public_key: "pk_4c4440eed53a6dd7637b96b2b82c0",
						image: "https://www.codekitwp.com/logo.svg"
					});

					const buyParam = this.$route.query.buy;
					if (buyParam) {
						const planMap = {
							unlimited: "unlimited",
							"single-site": "1",
							"5-sites": "5",
							"3-sites": "5"
						};
						const licenseType = planMap[buyParam];
						if (licenseType) {
							this.openPopup(licenseType, this.$route.query.trial === "true" || this.$route.query.trial === "free");
						}
					}
				})();
			};

			document.getElementsByTagName("head")[0].appendChild(fsPopupScript);
		}, 500);
	},
	methods: {
		openPopup(licenseType, isTrial = false) {
			if (!this.handler) {
				const base = `https://checkout.freemius.com/mode/dialog/plugin/7183/plan/12313/licenses/${licenseType}/`;
				window.location.href = isTrial ? `${base}?trial=free` : `${base}billing_cycle/${this.billingCycle}/`;
				return;
			}

			const checkoutOptions = {
				name: "CodeKit",
				licenses: licenseType,
				purchaseCompleted(response) {},
				success(response) {}
			};

			if (isTrial) {
				checkoutOptions.trial = "free";
			} else {
				checkoutOptions.billing_cycle = this.billingCycle;
			}

			const couponCode = this.$route.query.coupon;
			if (couponCode) {
				checkoutOptions.coupon = couponCode;
			}

			this.handler.open(checkoutOptions);
		}
	}
};
</script>
