# cloud-flare-
import
import { defineConfig, exports } from "cf/config";
import * as entrypoint from "./src/index.ts" with { type: "cf-worker" };

export default defineConfig({
  worker: {
  	name: "my-worker",
  	entrypoint,
  	// Set this to today's date
  	compatibilityDate: "2026-12-13",
  	exports: {
  		MyWorkflow: exports.workflow({
  			name: "my-workflow",
  			concurrency: {
  				limit: 10,
  			},
  		}),
  	},
  },
});