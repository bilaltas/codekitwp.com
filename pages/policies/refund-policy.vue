<template>
	<main id="refund-policy">
		<div class="content policy-page">
			<div class="container pt-6 pb-24 mx-auto md:pt-20">
				<h1>Refund Policy for CodeKit</h1>
				<p>We stand behind CodeKit’s quality and your satisfaction with it is important to us. Every CodeKit PRO purchase is backed by a straightforward <strong>7-day money-back guarantee</strong>.</p>

				<p>If you are not satisfied with CodeKit PRO for any reason within 7 days of your original purchase, we will issue a full 100% refund — no complicated hoops required.</p>
				<ul>
					<li><strong>7-Day Window:</strong> Refund requests must be submitted within 7 calendar days of the original purchase date.</li>
					<li><strong>Simple Process:</strong> Email us at <a class="font-medium text-red-600 underline" href="mailto:support@codekitwp.com">support@codekitwp.com</a> with your order email or license ID and we will process your full refund promptly.</li>
					<li><strong>Subscriptions &amp; Renewals:</strong> You can cancel automatic renewals anytime from your <NuxtLink class="font-medium text-red-600 underline" to="/account/">Account</NuxtLink> panel. Your existing published codes continue running safely on your site.</li>
					<li><strong>After 7 Days:</strong> Refunds are generally not granted after 7 days unless required by applicable consumer law, though we are always happy to help troubleshoot any technical issue via <a class="font-medium text-red-600 underline" href="mailto:support@codekitwp.com">support@codekitwp.com</a>.</li>
				</ul>

				<p>Need help or want to request a refund? Email <a class="font-medium text-red-600 underline" href="mailto:support@codekitwp.com">support@codekitwp.com</a> or visit our <NuxtLink class="font-medium text-red-600 underline" to="/support/">Support page</NuxtLink>.</p>
			</div>
		</div>
	</main>
</template>

<script>
export default {
	head() {
		return {
			title: "Refund Policy"
		};
	}
};
</script>

<style lang="scss">
.policy-page p {
	@apply text-dark-600 leading-[1.7] my-3 text-[18px];
}

.policy-page h1 {
	@apply text-4xl font-bold tracking-tight mt-5 mb-4 text-dark-800;
}
.policy-page h2 {
	@apply text-3xl font-bold tracking-tight mt-10 text-dark-800;
}

.policy-page ul {
	@apply list-disc pl-5;
}

.policy-page ul li {
	@apply text-dark-600 leading-[1.7] my-1 text-[18px];
}
</style>
