---
layout: default
title: Projects
name: Projects
permalink: /projects/
---


<div class="table-responsive">
	<table class="table table-bordered table-hover table-stack"> 
		<thead class="thead-light">
			<tr>
				<th> Name </th>
				<th> Funding </th>
				<th> Lead </th>
				<th> Year </th>
				<th> Type </th>
				<th> Status </th>
			</tr>
		</thead>
		<tbody>
			{% for project in site.projects reversed %}
			<tr> 
				<td scope="row" >
					<a href="{{ project.url | relative_url }}">
						{{ project.title }}
					</a>
				</td>
				<td data-label="Funding"> 
					{{ project.funding }}
				</td>
				<td data-label="Lead">
					{{ project.lead }}
				</td>
				<td data-label="Year"> 
					{{ project.year }}
				</td>
				<td data-label="Type">
					{{ project.type }}
				</td>
				<td data-label="Status">
					{{ project.status }}
				</td>
			</tr>
			{% endfor %}
		</tbody>
	</table>
</div>