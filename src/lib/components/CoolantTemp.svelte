<script lang="ts">

    let {x, y, engnineCoolant, chargeCoolant} : {x: number, y: number, engnineCoolant: number, chargeCoolant: number} = $props()


    const min = -10;
    const max = 150;

    let range = $derived(Math.abs(min) + max)

    const radius = 200;

    const xLeft = x- radius /3;
    const xRight = x+radius / 3;

    const minRotation = -45;
    const maxRotation = 45;
    let rangeRotation = $derived(Math.abs(minRotation) + maxRotation);
</script>

<circle cx={x} cy={y} r={radius} fill="white" stroke="black" />



<circle cx={xLeft} cy={y} r=20 fill="black"/>
<g
	transform="rotate({engnineCoolant / range * rangeRotation} {xLeft} {y})"
	style="will-change: transform;"
>
	<line x1={xLeft - 100} y1={y} x2={xLeft} y2={y} stroke="black" class="stroke-3" />
</g>



<circle cx={x + radius / 3} cy={y} r=20 fill="black"/>

