"""Example FastAPI endpoint (documented example).

    Utvidelse til services/mcp-server/app.py

    This file contains a small, self-contained example of a FastAPI
    endpoint that returns a random fact in an MCP-compliant response
    format. It's intended as documentation / examples under `doc/`.
"""

class FactRequest(BaseModel):
	category: str = "general"


@app.post("/fact")
async def get_random_fact(request: FactRequest):
	"""Få et tilfeldig interessant faktum.

	Returns an MCP-compliant response object with both a textual
	representation (in `content`) and the structured data under
	`structuredContent`.
	"""

	facts = {
		"general": [
			"Honningbien produserer mat spist av mennesker.",
			"Bananer er bær, men jordbær er ikke det.",
		],
		"space": [
			"En dag på Venus er lengre enn året sitt.",
			"Saturn ville flyte i vann.",
		],
	}

	fact = random.choice(facts.get(request.category, facts["general"]))
	result = {"category": request.category, "fact": fact}

	# MCP-compliant response format
	return {
		"content": [{"type": "text", "text": json.dumps(result)}],
		"structuredContent": result,
		"isError": False,
	}