<template>
	<main id="account">
		<h1 style="display: none;">My Account</h1>
		<div class="relative min-h-[700px] bg-dark-50">
			<div
				v-if="isPortalLoading"
				class="absolute inset-0 z-20 flex items-center justify-center px-5 py-12 bg-dark-50"
				aria-live="polite"
			>
				<div class="w-full max-w-md p-8 text-center bg-white border rounded-lg shadow-sm border-dark-100">
					<div class="inline-flex items-center justify-center w-11 h-11 mb-4 rounded-full bg-red-50">
						<svg class="w-6 h-6 text-red-500 animate-spin" xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" aria-hidden="true">
							<circle class="opacity-25" cx="12" cy="12" r="10" stroke="currentColor" stroke-width="3" />
							<path class="opacity-85" fill="currentColor" d="M4 12a8 8 0 018-8V0C5.373 0 0 5.373 0 12h4z" />
						</svg>
					</div>
					<h2 class="text-lg font-semibold text-dark-800">Loading your CodeKit Customer Portal...</h2>
					<p class="mt-2 text-sm text-dark-500">Manage your licenses, invoices, renewals, and PRO downloads.</p>

					<div class="mt-6 space-y-2.5 animate-pulse" aria-hidden="true">
						<div class="h-3 rounded bg-dark-100"></div>
						<div class="w-5/6 h-3 mx-auto rounded bg-dark-100"></div>
						<div class="w-4/6 h-3 mx-auto rounded bg-dark-100"></div>
					</div>

					<div v-if="slowLoad" class="pt-4 mt-6 text-xs border-t text-dark-500 border-dark-100 space-y-3">
						<p>
							Taking longer than usual? An ad blocker or privacy extension may block <code>customers.freemius.com</code>. Allow it for this page or email
							<a href="mailto:support@codekitwp.com" class="font-medium text-red-500 hover:underline">support@codekitwp.com</a>.
						</p>
						<button
							type="button"
							class="px-3 py-1.5 text-xs font-medium border rounded text-dark-700 border-dark-200 hover:bg-dark-50 focus:outline-none focus:ring-2 focus:ring-red-500"
							@click="markPortalReady"
						>
							Reveal portal anyway
						</button>
					</div>
				</div>
			</div>

			<div id="dashboard">
				<div id="fs_dashboard_anchor"></div>
			</div>
		</div>
		<OrganismsFAQ />
		<OrganismsCTA />
	</main>
</template>

<script>
export default {
	data() {
		return {
			isPortalLoading: true,
			slowLoad: false,
			jqueryTimer: null,
			slowTimer: null,
			iframeSettleTimer: null
		};
	},
	head() {
		return {
			title: "My Account",
			script: [
				{
					type: "module",
					src: "https://ajax.googleapis.com/ajax/libs/jquery/3.5.1/jquery.min.js"
				}
			]
		};
	},
	mounted() {
		this.slowTimer = setTimeout(() => {
			if (this.isPortalLoading) {
				this.slowLoad = true;
			}
		}, 8000);

		let retries = 0;
		const waitForJQueryAndMount = () => {
			if (typeof window.jQuery !== "undefined" || retries >= 40) {
				this.loadFreemiusPortal();
				return;
			}
			retries += 1;
			this.jqueryTimer = setTimeout(waitForJQueryAndMount, 50);
		};
		waitForJQueryAndMount();
	},
	beforeDestroy() {
		if (this.jqueryTimer) clearTimeout(this.jqueryTimer);
		if (this.slowTimer) clearTimeout(this.slowTimer);
		if (this.iframeSettleTimer) clearTimeout(this.iframeSettleTimer);
		const existingContainer = document.getElementById("fs_dashboard_container");
		if (existingContainer && existingContainer.parentNode) {
			existingContainer.parentNode.removeChild(existingContainer);
		}
	},
	methods: {
		markPortalReady() {
			this.isPortalLoading = false;
			this.slowLoad = false;
			if (this.slowTimer) {
				clearTimeout(this.slowTimer);
				this.slowTimer = null;
			}
			if (this.iframeSettleTimer) {
				clearTimeout(this.iframeSettleTimer);
				this.iframeSettleTimer = null;
			}
		},
		initPortal() {
			if (typeof window.FS === "undefined" || !window.FS.Members) return;

			const existingContainer = document.getElementById("fs_dashboard_container");
			if (existingContainer && existingContainer.parentNode) {
				existingContainer.parentNode.removeChild(existingContainer);
			}

			const css = {
				position: "relative",
				top: "auto",
				bottom: "auto",
				left: "auto",
				right: "auto",
				height: "700px",
				zIndex: "2"
			};

			const params = {
				css,
				public_key: "pk_48290c5d508d15800eecfc1dc7096",
				store_id: 3161,
				afterLoad: () => {
					this.markPortalReady();
				}
			};

			window.FS.Members.configure(params).open(params);

			const iframe = document.querySelector("#fs_dashboard_container iframe");
			if (iframe) {
				iframe.addEventListener(
					"load",
					() => {
						if (!this.isPortalLoading) return;
						if (this.iframeSettleTimer) clearTimeout(this.iframeSettleTimer);
						this.iframeSettleTimer = setTimeout(() => {
							this.markPortalReady();
						}, 1500);
					},
					{ once: true }
				);
			}
		},
		loadFreemiusPortal() {
			if (typeof window.FS !== "undefined" && window.FS.Members) {
				this.initPortal();
				return;
			}

			const userDashboardScript = document.createElement("script");
			const date = new Date();
			const cacheKiller = date.getFullYear() + "-" + date.getMonth() + "-" + date.getDate() + " " + date.getHours();

			userDashboardScript.type = "text/javascript";
			userDashboardScript.src = "https://customers.freemius.com/dashboard.js?ck=" + cacheKiller;
			userDashboardScript.onload = () => {
				this.initPortal();
			};
			userDashboardScript.onerror = () => {
				this.slowLoad = true;
			};

			document.getElementsByTagName("head")[0].appendChild(userDashboardScript);
		}
	}
};
</script>

<style lang="scss">
#account #fs_dashboard_container [id^="loader_"] {
	display: none !important;
}
</style>
