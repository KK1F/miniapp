<script>	
function pay(){
    fetch('https://its.mouamle.space/api/payment', {
        method: 'POST',
        headers: {
            'Content-Type': 'application/json',
            'Authorization': token
        },
    }).then(res => res.json()).then(data => {
        my.tradePay({
            paymentUrl: data.url,
            success: (res) => {
                my.alert({
                    content: "Payment successful",
                });
            },
        });
    }).catch(err => {
        my.alert({
            content: "Payment failed",
        });
    });
}

</script>

<main>
	<h1>Welcome to Svelte!</h1>
	<button onclick={pay}>
		Pay Now
	</button>
</main>

<style>
	main {
		text-align: center;
		padding: 1em;
		max-width: 240px;
		margin: 0 auto;
	}

	h1 {
		color: #ff3e00;
		text-transform: uppercase;
		font-size: 4em;
		font-weight: 100;
	}
</style>