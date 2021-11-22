For svelteWeb3 to work with Svelte (rollup) you need to modify your `rollup.config.js`

```
export default {
	input: 'src/main.ts',
	output: {
		...,
		inlineDynamicImports: true,
	},
	context: 'window',
	plugins: [
		...,
		resolve({
			...,
			preferBuiltins: false,
		}),
		...
	],
};
```