# Proposed data model
UUID IDs, UTC timestamps, foreign keys, migrations and ownership checks.
- users: email unique, password_hash, timestamps
- learner_profiles: user_id unique, age_group, education_level, language, goals, preferences
- documents: user_id, filename, private storage key, status, error, timestamps
- document_chunks: document_id, text, page/section, embedding, ordinal
- conversations: user_id, mode, selected document IDs
- messages: conversation_id, role, content, timestamps
- message_citations: message_id, chunk_id, supporting excerpt
- learning_sessions: user_id, topic, selected documents, state
- concepts: session_id, objective
- assessments: session_id, type, state
- assessment_questions: assessment_id, concept_id, prompt, options, private answer key, marks
- assessment_attempts: assessment_id, user_id, score, submitted_at
- learner_answers: attempt_id, question_id, response, marks
- knowledge_gaps: session_id, concept_id, evidence, teaching recommendation
- concept_mastery: user_id, concept_id, score, status
Finalize columns and constraints during authorized backend stages. Enforce idempotent transactional submissions and cascading or explicitly managed deletion. No real personal data in fixtures.
