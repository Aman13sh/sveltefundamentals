
<script lang="ts">
    
import rates from "./dummy-rates";
    let baseValue = $state(1);
    let baseCurrency = $state('usd')
    let baseRates = $derived(rates[baseCurrency])
    let targetCurrency = $state('eur')
    let targetValue = $derived(baseValue && baseRates[targetCurrency] &&
     baseValue * baseRates[targetCurrency])
    $inspect(baseRates)
</script>


<div class="wrapper">
    <div class="base">
        <input type="number" bind:value={() => baseValue , (value)=> {
            if(value < 0 ){
                baseValue = 1;
                return
            }
            baseValue = value
        }}>
        <select bind:value={baseCurrency}>
            <option value="usd">United states Dollar</option>
            <option value="eur">Euro</option>
            <option value="gbp">Pound Streling</option>
        </select>
    </div>
    <div class="target">
        <input value={targetValue} type="number"/>
         <select bind:value={targetCurrency}>
            <option value="usd">United states Dollar</option>
            <option value="eur">Euro</option>
            <option value="gbp">Pound Streling</option>
        </select>

    </div>
</div>