<template>
	<main id="tos">
		<div class="content policy-page">
			<div class="container pt-6 pb-24 mx-auto md:pt-20">
				<h1>Website Terms and Conditions of Use</h1>

				<h2>1. Terms</h2>

				<p>By accessing this Website, accessible from https://www.codekitwp.com, you are agreeing to be bound by these Website Terms and Conditions of Use and agree that you are responsible for compliance with any applicable local laws. If you disagree with any of these terms, you are prohibited from accessing this site. The materials contained in this Website are protected by copyright and trade mark law.</p>

				<h2>2. Use License</h2>

				<p>Permission is granted to temporarily download one copy of the materials on CodeKit's Website for personal, non-commercial transitory viewing only. This is the grant of a license, not a transfer of title, and under this license you may not:</p>

				<ul>
					<li>modify or copy the materials;</li>
					<li>use the materials for any commercial purpose or for any public display;</li>
					<li>attempt to reverse engineer any software contained on CodeKit's Website;</li>
					<li>remove any copyright or other proprietary notations from the materials; or</li>
					<li>transfer the materials to another person or "mirror" the materials on any other server.</li>
				</ul>

				<p>This license shall automatically terminate if you violate any of these restrictions and may be terminated by CodeKit at any time. Upon terminating your viewing of these materials or upon the termination of this license, you must destroy any downloaded materials in your possession whether in electronic or printed format.</p>

				<h2>3. Disclaimer</h2>

				<p>All the materials on CodeKit’s Website are provided "as is". CodeKit makes no warranties, expressed or implied, and hereby disclaims and negates all other warranties. Furthermore, CodeKit does not make any representations concerning the accuracy or reliability of the use of the materials on its Website or otherwise relating to such materials or any sites linked to this Website.</p>

				<h2>4. Limitations</h2>

				<p>In no event shall CodeKit or its suppliers be liable for any damages arising out of the use or inability to use the materials on CodeKit’s Website, even if CodeKit or an authorized representative has been notified orally or in writing of the possibility of such damage. Some jurisdictions do not allow limitations on implied warranties or limitations of liability for consequential or incidental damages, so these limitations may not apply to you.</p>

				<h2>5. Revisions and Errata</h2>

				<p>The materials appearing on CodeKit’s Website may include technical, typographical, or photographic errors. CodeKit does not warrant that any of the materials on its Website are accurate, complete, or current. CodeKit may make changes to the materials contained on its Website at any time without notice.</p>

				<h2>6. Links</h2>

				<p>CodeKit has not reviewed all of the sites linked to its Website and is not responsible for the contents of any such linked site. The inclusion of any link does not imply endorsement by CodeKit of the site. Use of any linked website is at the user’s own risk.</p>

				<h2>7. Site Terms of Use Modifications</h2>

				<p>CodeKit may revise these Terms of Use for its Website at any time without prior notice. By using this Website, you are agreeing to be bound by the then-current version of these Terms and Conditions of Use.</p>

				<h2>8. Your Privacy</h2>

				<p>Please read our <NuxtLink to="/policies/privacy-policy/" class="text-red-900 underline">Privacy Policy</NuxtLink>.</p>

				<h2>9. Payments and Billing</h2>

				<p>Purchases are handled by Freemius, Inc., our Merchant of Record, which manages payment processing, billing, and applicable sales taxes. Purchases are also subject to the Freemius terms presented at checkout. We remain responsible for providing the product and product support under these Terms.</p>

				<h2>10. Governing Law</h2>

				<p>Any claim related to CodeKit's Website shall be governed by the laws of the Republic of Turkey without regard to its conflict of law provisions.</p>
			</div>
		</div>
	</main>
</template>

<script>
export default {
	head() {
		return {
			title: "Terms of Service"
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
