# Q1. Find the Mirror Exception

| Field | Value |
|-------|-------|
| **Platform** | LeetCode |
| **Difficulty** | Easy |
| **Language** | cpp |
| **Solved On** | December 13, 2026 |
| **Link** | [View Problem](https://leetcode.com/problems/find-the-mirror-exception/) |
| **Runtime** | 14 ms |
| **Memory** | 36.1 MB |

## Problem Description

<p>You are given an integer array <code>nums</code>.</p>
<p>An integer in <code>nums</code> is a <strong>Mirror Exception</strong> if reversing its digits (ignoring leading zeros) produces an integer that is not in <code>nums</code>.</p>
<p>Return the <strong>value</strong> of the Mirror Exception, or -1 if none exists.</p>
<p>It is guaranteed that <strong>at most</strong> one <strong>distinct</strong> value in <code>nums</code> is a Mirror Exception, even if it appears multiple times.</p>
<p>&nbsp;</p>
<p><span class="float-right -my-0.5 ml-2 inline-flex select-none items-center" data-example-lang-controls=""><span role="group" class="inline-flex h-6 items-center rounded-sd-md bg-sd-muted p-0.5" data-example-lang-toggle=""><button type="button" aria-pressed="true" class="h-5 max-w-[10rem] truncate whitespace-nowrap rounded-sd-sm border px-2 text-xs font-normal leading-none border-sd-border bg-sd-background text-sd-foreground">Original</button><button type="button" aria-pressed="false" class="h-5 max-w-[10rem] truncate whitespace-nowrap rounded-sd-sm border px-2 text-xs font-normal leading-none border-transparent text-sd-muted-foreground hover:text-sd-foreground">C++</button></span></span><strong class="example">Example 1:</strong></p>

<div class="example-block">
<p><strong>Input:</strong> <span class="example-io">nums = [19,18,18,18,91]</span></p>

<p><strong>Output:</strong> <span class="example-io">18</span></p>

<p><strong>Explanation:</strong></p>

<ul>
	<li>The distinct integers in <code>nums</code> are 18, 19, and 91.</li>
	<li>The reverse of 19 is 91, which is present in <code>nums</code>.</li>
	<li>The reverse of 91 is 19, which is present in <code>nums</code>.</li>
	<li>The reverse of 18 is 81, which is not present in <code>nums</code>.</li>
	<li>Therefore, 18 is the Mirror Exception.</li>
</ul>
</div>

<p><strong class="example">Example 2:</strong></p>

<div class="example-block">
<p><strong>Input:</strong> <span class="example-io">nums = [7]</span></p>

<p><strong>Output:</strong> <span class="example-io">-1</span></p>

<p><strong>Explanation:</strong></p>

<ul>
	<li>The reverse of 7 is 7 itself, which is present in <code>nums</code>.</li>
	<li>Therefore, no Mirror Exception exists, and we return -1.</li>
</ul>
</div>

<p>&nbsp;</p>
<p><strong>Constraints:</strong></p>

<ul>
	<li><code>1 &lt;= nums.length &lt;= 100</code></li>
	<li><code>1 &lt;= nums[i] &lt;= 100</code></li>
	<li>It is guaranteed that <strong>at most</strong> one <strong>distinct </strong>value in nums is a Mirror Exception.</li>
</ul>

